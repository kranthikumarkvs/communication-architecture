# 12 — Reliability and error handling

Confidence for this document: CONFIRMED for behaviour inside the code, and for the queue settings, which were read from the infrastructure definitions on 18 December 2026 (see [24](24-messaging-infrastructure-and-alerting.md)). A definition is not observed runtime state.

**Update, 18 December 2026.** The first version said the attempt limit and the dead-letter queues were unknown. They are known now: two receives per command, then a dead-letter queue. Sections 1, 2, 4, 5 and 7 are corrected accordingly, and section 9 is new.

## 1. The delivery model in one paragraph

Every send is a command published to SNS, copied to an SQS queue and handled by a consumer. A handler that returns no error deletes the message. A handler that returns an error leaves the message on the queue, and it is delivered once more, about two minutes later. After a second failure the queue moves it to a dead-letter queue. Nothing in the `communications` send paths remembers that a command was already handled. The result is **at-least-once processing with no deduplication in `communications`**: a message can be lost before it is published, and it can be sent more than once after a partial failure. `automations` has a guard of its own that stops it requesting the same message twice. It is described in section 8 and does not change what happens after a command is published.

## 2. How retries work

| Aspect | `communications` consumers | `push-notifications` consumer | Evidence |
|---|---|---|---|
| Library | Shared `message-libs-go` SQS driver | Own consumer in `pkg/aws` | `communications/vendor/github.com/glofoxinc/message-libs-go/sqs/driver_v1.go:L160-L199`, `communications/pkg/aws/sqs_consumer_interfaces.go:L165-L187` |
| Batch and visibility | 10 messages per receive, 120-second visibility | 1 message per receive, 30-minute visibility, 6 workers (platform values) | `communications/cmd/communications/internal/queue/consumer.go:L13-L16`, `communications/.circleci/deployment-config/push-notifications/platform.tfvars:L33-L37` |
| On handler error | Visibility is reset to 120 seconds, so the message returns after two minutes | Nothing is changed unless the error is a typed retryable error; the message returns when the 30 minutes expire | `communications/cmd/communications/internal/queue/smsconsumer.go:L64-L66`, `communications/pkg/aws/sqs_consumer_interfaces.go:L165-L217` |
| Back-off | None. Fixed interval | None | same |
| Attempt limit | Two receives. Set by the queue's redrive policy, not by the service | Two receives | `gf-app-infra/modules/sqs/variables.tf:L47-L51`, `gf-app-infra/modules.tf:L2299-L2310`, `gf-app-infra/modules.tf:L1349-L1363` |
| Dead-letter queue | One per queue, kept 14 days. Nothing in `communications` reads it | One, kept 14 days | `gf-app-infra/modules/sqs/main.tf:L4-L14`. `automations` queues are built the same way, and that repository holds a triage tool for its dead-letter queues: `automations/scripts/dlq-triage/README.md:L1-L66`. See section 8 |
| Time a command may wait unconsumed | One day, then the queue deletes it | One day | `gf-app-infra/modules/sqs/variables.tf:L59-L63` |
| Late handling | If the visibility window has already passed when a worker picks the message up, it is skipped without processing | — | `communications/vendor/github.com/glofoxinc/message-libs-go/sqs/driver_v1.go:L160-L166` |

The consent queue is different on purpose: one message at a time with a two-hour visibility, because one message is a whole-location bulk job (`communications/cmd/communications/internal/queue/consent_consumer.go:L15-L18`, `communications/cmd/communications/internal/queue/consent_consumer.go:L52-L54`).

**What the redrive policy means in practice.** A command that can never succeed (for example a location whose SMS configuration is incomplete) is tried twice, two minutes apart, and then waits in a dead-letter queue that nothing in this code reads. The same happens to every command that meets a provider outage longer than two minutes. Six of the nine `communications` dead-letter queues have an alarm; the WhatsApp, email-to-address and new-member ones do not. No replay tool for `communications` was found. See [24](24-messaging-infrastructure-and-alerting.md), sections D.1 and H.3.

## 3. Retries inside a single attempt

| Call | Retry | Evidence |
|---|---|---|
| Core API member lookup | Up to 3 attempts, linear back-off | `communications/cmd/communications/internal/member/client.go:L125-L152` |
| Core API location lookup | Retry wrapper | `communications/cmd/communications/internal/location/client_impl.go:L150` |
| GymSales outbound message and template fetch | Up to 3 attempts on 5xx, 200 ms linear back-off | `communications/cmd/communications/internal/gymsales/client.go:L57-L83`, `communications/cmd/communications/internal/gymsales/client.go:L116-L146` |
| GymSales status | 3-second timeout | `communications/cmd/communications/internal/gymsales/client.go:L32` |
| SendGrid | None | `communications/cmd/communications/internal/sendgrid/client.go:L38-L79` |
| Twilio | None in Glofox code | `communications/cmd/communications/internal/twilio/sms.go:L58-L74` |
| FCM, APNs | None | `communications/cmd/push-notifications/usecases/notification/consumer.go:L341-L347` |
| Circuit breakers, bulkheads, provider rate-limit handling | NOT FOUND in the analysed repositories |  |

## 4. Failure catalogue

Each row is a specific failure and what the code does. "Silent" means no error reaches the caller and no failure record is stored.

### Before the queue

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 1 | Email API cannot publish a recipient's command | Logged. API still returns 200. That recipient gets nothing. **Silent loss** | `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L79-L88` |
| 2 | SMS API cannot publish for one of several recipients | API returns an error, but earlier recipients are already queued. A client retry queues them again. **Duplicate risk** | `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L34-L43` |
| 3 | Push group message: one batch fails to publish | Response reports failure; earlier batches already sent. A retry resends them | `communications/cmd/push-notifications/usecases/pushnotification/mobile_notification_publish.go:L122-L131` |
| 4 | Core API cannot publish a transactional email | Falls back to direct SMTP through SendGrid, bypassing consent, blocklist and history | `api/app/Glofox/Domain/Transactional/Sender.php:L91-L101` |
| 5 | `automations` cannot publish | Exception; the workflow step fails and its queue message is not acknowledged | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java:L72-L80` |

### SMS

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 6 | No consent | Acknowledged. Nothing stored. **Silent** | `communications/cmd/communications/internal/usecases/sendsms/handler.go:L126-L135` |
| 7 | No or invalid phone; not enough credits | Acknowledged. Transaction stored as `NO_PHONE` or `NO_CREDIT` | `communications/cmd/communications/internal/usecases/sendsms/service.go:L298-L380` |
| 8 | Debit succeeded, audit write failed | Error; retried; **credits debited twice** | `communications/cmd/communications/internal/usecases/sendsms/service.go:L159-L167` |
| 9 | Twilio rejected the message | Credits refunded, `FAILED` transaction and `REFUND` audit written, error returned, so the command is **retried once**, two minutes later, and then parked in the dead-letter queue | `communications/cmd/communications/internal/usecases/sendsms/service.go:L178-L184`, `communications/cmd/communications/internal/usecases/sendsms/service.go:L200-L220` |
| 10 | Twilio accepted, transaction write failed | Error; retried; **SMS sent twice and debited twice** | `communications/cmd/communications/internal/usecases/sendsms/service.go:L186-L194` |
| 11 | Missing or incomplete SMS configuration | Error on both attempts, then the dead-letter queue | `communications/cmd/communications/internal/usecases/sendsms/service.go:L273-L296` |

Row 9 deserves attention: a permanent Twilio rejection (for example a blocked number) is treated the same as a temporary one. The second attempt writes another failed transaction and another debit-refund pair, and the command then sits in the dead-letter queue.

### Email

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 12 | Recipient not found, blocked domain, no consent | Acknowledged. Nothing stored. **Silent** | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L85-L104` |
| 13 | SendGrid returned an error | `FAILED` row for the four staff source types, error returned, retried | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L106-L121` |
| 14 | SendGrid accepted, then the process stopped before acknowledging | Redelivered; **email sent twice** | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L106-L134` |
| 15 | History write, attachment cleanup or interaction write failed | Logged only | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L123-L132` |
| 16 | An email with attachments was sent and its attachments deleted, then the process stopped before acknowledging | Redelivered once; the attachment download now fails, so the email is not duplicated and the command ends in the dead-letter queue | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L131-L153` (PARTIALLY VERIFIED: follows from the order of operations; not exercised) |

### Push

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 17 | Member inactive, no device, no consent | Acknowledged. **Silent** | `communications/cmd/communications/internal/usecases/sendpush/service.go:L294-L305` |
| 18 | Event publish failed after the feed record was saved | Retried; the member's in-app feed can show the notification twice | `communications/cmd/communications/internal/usecases/sendpush/service.go:L127-L134` |
| 19 | FCM or APNs rejected a token | Counted in the log document. Not retried | `communications/cmd/push-notifications/usecases/notification/consumer.go:L588-L605` |
| 20 | APNs certificate missing | Warning; iOS devices skipped; acknowledged | `communications/cmd/push-notifications/usecases/notification/consumer.go:L377-L384` |
| 21 | Unparseable event or missing branch ID | Error; the message returns after 30 minutes for a second and last attempt, then goes to the dead-letter queue | `communications/cmd/push-notifications/usecases/notification/consumer.go:L81-L110` |

### WhatsApp

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 22 | Not eligible, no consent, limit reached | Acknowledged. **Silent** | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L320-L373` |
| 23 | GymSales returned 4xx | Slot released, acknowledged. **Silent**, including session-window rejections | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L591-L637` |
| 24 | GymSales returned 5xx or timed out | Slot released, error, retried with a **new** idempotency key; duplicate possible if GymSales did store the first one. GymSales does not read the key at all (see [28](28-gymsales-side-of-whatsapp.md), observation I9) | `communications/cmd/communications/internal/gymsales/client.go:L116-L146` |

### Consent

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 25 | `communications` unavailable when a member changes consent | Core API logs the error and still answers 204. **Silent**; the change is lost | `api/app/Glofox/Domain/Users/Services/Consent/SetConsentService.php:L84-L92` |
| 26 | Bulk consent job fails part-way | Slack alert; the queue message returns after two hours and the job starts again from the beginning, once. A second failure parks it in the dead-letter queue | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L500-L547` |
| 27 | Bulk job runs longer than two hours | The message becomes visible and a second run can start alongside the first | `communications/cmd/communications/internal/queue/consent_consumer.go:L15-L18` (PARTIALLY VERIFIED: depends on job duration) |

### Provider callbacks

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 28 | Same SendGrid event delivered twice | Dropped by event ID in the reports service | `communications/cmd/communications-reports/internal/usecases/webhook/handler.go:L89-L109` |
| 29 | Same inbound SMS delivered twice | Rejected by message SID with an error response | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L109-L113` |
| 30 | Twilio status callback for an unknown request | Raw report is still stored | `communications/cmd/communications/internal/usecases/webhook/sms_callback/service.go:L38-L73` |

### Provisioning

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 31 | Twilio resources created, database save failed | Slack alert only. The sub-account exists without a matching record | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L545-L558` |
| 32 | Twilio call failed mid-way | Sub-account closed as a rollback | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L630-L697` |

## 5. Loss and duplication at a glance

```mermaid
flowchart LR
    A["Initiator"] -->|"publish"| B(["SNS"])
    B --> C[["SQS"]]
    C --> D["Consumer"]
    D -->|"provider call"| E["Provider"]
    D -->|"record"| F[("Database")]
    L1["LOSS: email publish error returns 200"] -.-> A
    L2["LOSS: silent acknowledge on no consent, blocked domain, 4xx"] -.-> D
    X1["DUPLICATE: client retry after partial publish"] -.-> A
    X2["DUPLICATE: error after provider accepted"] -.-> D
    U["LIMIT: two receives, then a dead-letter queue.<br/>One day unconsumed, then deleted"] -.-> C
```

## 6. Ordering, concurrency and load

| Topic | Finding | Evidence |
|---|---|---|
| Ordering | No ordering guarantee. Queues are consumed in parallel batches. Nothing in code uses FIFO queues or sequence numbers | `communications/cmd/communications/internal/queue/consumer.go:L40-L88` |
| Priority | A separate priority email queue and consumer exist in production, filtered on a `message_group` attribute. The only publisher of that attribute is `auth-v2`, for sign-in and verification codes | `communications/cmd/communications/internal/queue/email_priority_consumer.go:L41`, `gf-app-infra/modules.tf:L2274-L2284`, `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L39-L42` |
| Scaling | The consumer deployment scales on the depth of the email queue only, up to 10 containers. SMS, WhatsApp and push share those containers | `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L8-L18` |
| Both deployables consume | The API deployment also has consumers enabled, so API containers process queue messages too | `communications/.circleci/deployment-config/communications/platform.tfvars:L33-L34` |
| Throttling toward providers | NOT FOUND. A large campaign reaches SendGrid, Twilio or GymSales as fast as consumers can work |  |
| Concurrency control for credits and allowances | Atomic conditional updates in MongoDB | `communications/cmd/communications/internal/repo/send_sms/repo.go:L29-L42`, `communications/cmd/communications/internal/repo/message_usage_counters/repo.go:L62-L81` |
| Scheduler overlap in `automations` | Distributed locks on each scheduled job | `automations/interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/triggers/TriggerExecutionScheduler.java:L24-L25` |

## 7. What a shared platform would need to add

These are observations drawn from the catalogue, not requirements stated anywhere in the code.

1. An idempotency key on every command. SMS carries `request_id`, but it is shared by all recipients of one request and is not used to deduplicate.
2. A distinction between permanent and temporary provider errors, so permanent ones are not retried.
3. An outcome record for every command, including "not sent" outcomes, so silent skips become visible.
4. A dead-letter process with an owner: an alarm on every dead-letter queue, a way to replay a parked command, and an attempt limit chosen per kind of failure. Today the limit is two for everything.
5. A synchronous error when a command cannot be accepted.

## 8. What `automations` adds before a command is published

*Added on 17 December 2026.* Everything above describes `communications`. Messages requested by `automations` pass four more controls first. The detail is in [23](23-automations-send-decisions.md).

| Control | Effect on reliability | Evidence |
|---|---|---|
| Guard against a second message from the same trigger or campaign message | A redelivered internal event does not request the message again, as long as the first attempt managed to write its record | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L60-L71`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteCampaignActionCommandHandler.java:L60-L73` |
| Record written after the send, failure to write it swallowed | A later redelivery can request the message again | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L95-L105` |
| Recipient limit per workflow trigger run | A trigger that matches too many recipients sends to nobody and keeps failing until the queue gives up | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/TargetLimitManager.java:L18-L27` |
| Listener failures rethrown | Redelivery by the queue, once. All ten `automations` queues allow two receives and have a dead-letter queue with an alarm | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/BaseEventListener.java:L143-L152`, `gf-app-infra/modules.tf:L1518-L1649`, `gf-cloudwatch-alarms/modules.tf:L1458-L1827` |
| Validity window on trigger events, read by a triage tool | An operator can tell an expired dead-lettered trigger from one that is still worth replaying | `automations/triggers/src/main/java/com/glofox/automations/triggers/domain/entities/TemporalValidityResolver.java:L17-L55`, `automations/scripts/dlq-triage/README.md:L1-L66` |

None of this covers the step after publishing. A send command that `communications` handles twice is still sent twice.

## 9. Other senders and publishers read on 18 December 2026

Each has its own failure behaviour. The detail is in the document named in the last column.

| Component | Behaviour that matters here | Evidence | Detail |
|---|---|---|---|
| `notifier-pusher`, all runtimes | Three receives, then a dead-letter queue with no alarm. A cache of finished tasks per message stops a redelivery from repeating work that already succeeded | `gf-app-infra/modules.tf:L641-L654`, `glofox/packages/notifier-pusher/src/Domain/Handler/AbstractEventHandler.ts:L83-L103` | [26](26-notifier-pusher-and-horus-sms.md) |
| `notifier-pusher`, Twilio runtime (Horus SMS path) | A failed Twilio call is reported to Horus for a refund and not retried | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L78-L84` | [26](26-notifier-pusher-and-horus-sms.md) |
| `users`, registration | Consent sync to `communications` and event publishing are not fatal and not retried. A lost `NEW_MEMBER_ADDED` means no welcome email | `users/cmd/users/internal/aggregation/service.go:L178-L186`, `users/cmd/users/internal/notifications/service.go:L38-L54` | [27](27-users-auth-and-audience-services.md) |
| `users`, device registration | Out-of-order and repeated events are harmless: the newest registration wins inside the database | `users/cmd/users/internal/device/internal/repository/repository.go:L40-L71` | [27](27-users-auth-and-audience-services.md) |
| `auth-v2` | A publish failure is returned to the caller; there is no retry in the service | `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L42-L47` | [27](27-users-auth-and-audience-services.md) |
| `member-aggregate` | An audience query is stopped after 30 seconds and not retried by the query engine | `member-aggregate/.circleci/deployment-config/member-aggregate/platform.tfvars:L51-L53` | [27](27-users-auth-and-audience-services.md) |
| GymSales, WhatsApp | A provider rejection is final. Other errors are retried three times. Outcomes do not reach Glofox at the analysed commits | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L8`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L143-L167` | [28](28-gymsales-side-of-whatsapp.md) |
