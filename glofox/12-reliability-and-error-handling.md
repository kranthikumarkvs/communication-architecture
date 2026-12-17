# 12 — Reliability and error handling

Confidence for this document: CONFIRMED for behaviour inside the code. PARTIALLY VERIFIED wherever the outcome depends on queue settings that are defined outside these repositories; those places are marked.

## 1. The delivery model in one paragraph

Every send is a command published to SNS, copied to an SQS queue and handled by a consumer. A handler that returns no error deletes the message. A handler that returns an error leaves the message on the queue, and it is delivered again later. Nothing in the send paths remembers that a command was already handled. The result is **at-least-once processing with no deduplication**: a message can be lost before it is published, and it can be sent more than once after a partial failure.

## 2. How retries work

| Aspect | `communications` consumers | `push-notifications` consumer | Evidence |
|---|---|---|---|
| Library | Shared `message-libs-go` SQS driver | Own consumer in `pkg/aws` | `communications/vendor/github.com/glofoxinc/message-libs-go/sqs/driver_v1.go:L160-L199`, `communications/pkg/aws/sqs_consumer_interfaces.go:L165-L187` |
| Batch and visibility | 10 messages per receive, 120-second visibility | 1 message per receive, 30-minute visibility, 6 workers (platform values) | `communications/cmd/communications/internal/queue/consumer.go:L13-L16`, `communications/.circleci/deployment-config/push-notifications/platform.tfvars:L33-L37` |
| On handler error | Visibility is reset to 120 seconds, so the message returns after two minutes | Nothing is changed unless the error is a typed retryable error; the message returns when the 30 minutes expire | `communications/cmd/communications/internal/queue/smsconsumer.go:L64-L66`, `communications/pkg/aws/sqs_consumer_interfaces.go:L165-L217` |
| Back-off | None. Fixed interval | None | same |
| Attempt limit | **Not in code.** Set by the queue's redrive policy | Same | NOT FOUND in the analysed repositories |
| Dead-letter queue | **Not in code** | Same | NOT FOUND. The only mention is a comment in a local script for `automations`: `automations/docker/localstack/automations.sh:L9-L33` |
| Late handling | If the visibility window has already passed when a worker picks the message up, it is skipped without processing | — | `communications/vendor/github.com/glofoxinc/message-libs-go/sqs/driver_v1.go:L160-L166` |

The consent queue is different on purpose: one message at a time with a two-hour visibility, because one message is a whole-location bulk job (`communications/cmd/communications/internal/queue/consent_consumer.go:L15-L18`, `communications/cmd/communications/internal/queue/consent_consumer.go:L52-L54`).

**Why the redrive policy matters.** If the production queues have no dead-letter queue, a command that can never succeed (for example a location whose SMS configuration is incomplete) is retried every two minutes until the message retention period ends. If they do, such commands stop after a few attempts and wait in a queue nobody in this code reads. Either way the behaviour is decided by infrastructure that was not provided. See [17 §3](17-unknowns-and-gaps.md).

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
| 9 | Twilio rejected the message | Credits refunded, `FAILED` transaction and `REFUND` audit written, error returned, so the command is **retried** and the cycle repeats every two minutes | `communications/cmd/communications/internal/usecases/sendsms/service.go:L178-L184`, `communications/cmd/communications/internal/usecases/sendsms/service.go:L200-L220` |
| 10 | Twilio accepted, transaction write failed | Error; retried; **SMS sent twice and debited twice** | `communications/cmd/communications/internal/usecases/sendsms/service.go:L186-L194` |
| 11 | Missing or incomplete SMS configuration | Error on every attempt. Poison message | `communications/cmd/communications/internal/usecases/sendsms/service.go:L273-L296` |

Row 9 deserves attention: a permanent Twilio rejection (for example a blocked number) is treated the same as a temporary one. Each retry writes another failed transaction and another debit-refund pair.

### Email

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 12 | Recipient not found, blocked domain, no consent | Acknowledged. Nothing stored. **Silent** | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L85-L104` |
| 13 | SendGrid returned an error | `FAILED` row for the four staff source types, error returned, retried | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L106-L121` |
| 14 | SendGrid accepted, then the process stopped before acknowledging | Redelivered; **email sent twice** | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L106-L134` |
| 15 | History write, attachment cleanup or interaction write failed | Logged only | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L123-L132` |
| 16 | An email with attachments was sent and its attachments deleted, then the process stopped before acknowledging | Redelivered; the attachment download now fails on every attempt, so the email is not duplicated but the command can never complete | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L131-L153` (PARTIALLY VERIFIED: follows from the order of operations; not exercised) |

### Push

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 17 | Member inactive, no device, no consent | Acknowledged. **Silent** | `communications/cmd/communications/internal/usecases/sendpush/service.go:L294-L305` |
| 18 | Event publish failed after the feed record was saved | Retried; the member's in-app feed can show the notification twice | `communications/cmd/communications/internal/usecases/sendpush/service.go:L127-L134` |
| 19 | FCM or APNs rejected a token | Counted in the log document. Not retried | `communications/cmd/push-notifications/usecases/notification/consumer.go:L588-L605` |
| 20 | APNs certificate missing | Warning; iOS devices skipped; acknowledged | `communications/cmd/push-notifications/usecases/notification/consumer.go:L377-L384` |
| 21 | Unparseable event or missing branch ID | Error; the message returns every 30 minutes | `communications/cmd/push-notifications/usecases/notification/consumer.go:L81-L110` |

### WhatsApp

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 22 | Not eligible, no consent, limit reached | Acknowledged. **Silent** | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L320-L373` |
| 23 | GymSales returned 4xx | Slot released, acknowledged. **Silent**, including session-window rejections | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L591-L637` |
| 24 | GymSales returned 5xx or timed out | Slot released, error, retried with a **new** idempotency key; duplicate possible if GymSales did store the first one | `communications/cmd/communications/internal/gymsales/client.go:L116-L146` |

### Consent

| # | Failure | Effect | Evidence |
|---|---|---|---|
| 25 | `communications` unavailable when a member changes consent | Core API logs the error and still answers 204. **Silent**; the change is lost | `api/app/Glofox/Domain/Users/Services/Consent/SetConsentService.php:L84-L92` |
| 26 | Bulk consent job fails part-way | Slack alert; the queue message returns after two hours and the job starts again from the beginning | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L500-L547` |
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
    U["UNKNOWN: attempt limit and dead-letter queue"] -.-> C
```

## 6. Ordering, concurrency and load

| Topic | Finding | Evidence |
|---|---|---|
| Ordering | No ordering guarantee. Queues are consumed in parallel batches. Nothing in code uses FIFO queues or sequence numbers | `communications/cmd/communications/internal/queue/consumer.go:L40-L88` |
| Priority | A separate priority email queue and consumer exist, filtered locally on a `message_group` attribute. No publisher of that attribute was found | `communications/cmd/communications/internal/queue/email_priority_consumer.go:L41`, `communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L63-L69` |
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
4. A defined attempt limit and a dead-letter process with an owner.
5. A synchronous error when a command cannot be accepted.
