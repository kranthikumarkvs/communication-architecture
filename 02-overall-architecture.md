# 02 — Overall architecture

## In plain language

A gym (a *location*, called a *branch* in older code) wants to message its members. Something decides a message should go out: a staff member presses send, a workflow fires, or the platform needs to send a receipt. That "something" does not talk to Twilio or SendGrid. It drops a small JSON command onto a shared message topic saying *send this text to this user at this location*.

The `communications` service picks the command up from a queue. It looks up the location and the member, decides whether the member has agreed to receive this kind of message, picks the right provider account for that location, and calls the provider. Providers call back later with delivery results, and `communications` records them.

The main send commands do not contain a phone number or an email address. They contain a `user_id` and a `location_id`, and contact details are resolved at send time from the Core API. Two exceptions exist: the to-address email command carries a raw address, and the older `SMS_TRIGGERED` and push events carry phone numbers or device tokens (see [15](15-cross-repository-dependencies.md), section 5).

## The verified send pattern

The same six stages appear for every channel. Not every channel implements every stage.

```mermaid
flowchart LR
    A["1. Initiate<br/>HTTP request or upstream service"] --> B["2. Publish command<br/>SNS commands topic"]
    B --> C["3. Queue per channel<br/>SQS"]
    C --> D["4. Handler<br/>location, recipient, consent, limits"]
    D --> E["5. Provider call"]
    E --> F["6. Record<br/>transaction, interaction"]
    E -. "provider webhook, later" .-> G["7. Status and inbound processing"]
```

| Stage | Email | SMS | WhatsApp | Push |
|---|---|---|---|---|
| 1. HTTP entry for staff sends | `POST /communications/v1/emails/send` | `POST /communications/v1/sms/send` | `POST /communications/v1/whatsapp/send` | None in `communications`. Legacy routes in `push-notifications` |
| 2. Command event | `SendEmailV1`, `SEND_EMAIL_FROM_TEMPLATE`, `SEND_EMAIL_TO_ADDRESS` | `SendSMSV1` | `SEND_WHATSAPP` | `SEND_PUSH` |
| 3. Queue | `communications-send-email-<env>` plus a priority queue and a to-address queue | `communications-send-sms-<env>` | `communications-send-whatsapp-<env>` | `communications-send-push-<env>` |
| 4a. Consent source | Core API member record, marketing only | Consent service (schema based) | Consent service (schema based) | Core API member record, marketing only |
| 4b. Other gates | Blocked-domain list | Credit balance per location | Monthly allowance per location | None |
| 5. Provider | SendGrid | Twilio | GymSales | Publishes a second event; `push-notifications` calls FCM and APNs |
| 6. Record | `email_messages` for four source types only | `message_transactions`, `message_credit_audits` | `message_usage_counters` only | `push_notifications` feed, `logs` |
| 7. Callbacks | SendGrid events → SNS → `communications-reports` | Twilio status and inbound webhooks | GymSales inbound webhook (consent keywords only) | None. FCM and APNs responses are synchronous |

Evidence for each cell is in the channel deep dives: [03](03-sms-deep-dive.md), [04](04-email-deep-dive.md), [05](05-push-notifications-deep-dive.md), [06](06-whatsapp-deep-dive.md).

## Runtime topology

| Deployable | Image | Role | Evidence |
|---|---|---|---|
| `communications-service` | `communications` | HTTP API. Consumers are also enabled in every environment file | `communications/.circleci/deployment-config/communications/platform.tfvars:L4-L9` and `communications/.circleci/deployment-config/communications/platform.tfvars:L33-L34` |
| `communications-consumer-service` | `communications` (same image) | Queue consumers, scaled on the depth of the email queue | `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L4-L18` |
| `push-notifications-service` | `push-notifications` | Device registration API, legacy push routes, FCM and APNs delivery | `communications/cmd/push-notifications/main.go:L45-L173` |
| `communications-reports` | `communications-reports` | Email insights API and event ingestion | `communications/cmd/communications-reports/main.go:L40` |
| `automations` plus scheduler variants | automations | Workflows, schedulers, listeners, gated by properties | `automations/src/main/resources/application.properties:L178-L181` |
| `horus` | horus | Legacy SMS and reports | `horus/.circleci/deployment-config/horus/platform.tfvars:L1` |

The variable files describe container services with `awsvpc` networking and a Fargate flag, in AWS region `eu-west-1`. The Terraform modules that interpret them are not in these repositories, so the meaning of individual flags (for example `ecs_service_enable = 0`) could not be established. Confidence: PARTIALLY VERIFIED.

One observation worth confirming with the owning team: the consumer switch `COMMUNICATIONS_CONSUMERS_ENABLED` is `true` in the variable files of **both** the API service and the consumer service in all seven environments. If both run in production, queue messages are consumed by API containers as well as consumer containers. The code default is also "enabled": `communications/cmd/communications/internal/runtimeflags/flags.go:L8-L18`.

## How the pieces connect

### Is there a centralised notification service?

Yes for delivery, no for orchestration. `communications` is the only code in these repositories that calls SendGrid's HTTP send API, Twilio's message API or GymSales. The one exception found is the Core API's SMTP fallback for transactional email (see [04](04-email-deep-dive.md), section C.6). There is no single component that receives a business event and chooses a channel. Channel choice is made upstream: an automation action is configured with a channel, and the executor factory dispatches on it (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L50-L63`). There is no fallback from one channel to another.

### Do channels have independent implementations?

Yes. Each channel has its own use-case package, handler, service and queue consumer, wired individually in `main` (`communications/cmd/communications/main.go:L351-L524`). They share the SNS publisher, the queue consumer base (`communications/cmd/communications/internal/queue/consumer.go:L40-L88`), the location and member clients, and the interaction client.

### Is there a shared communication abstraction?

Only at the edges. The four command schemas share the fields `user_id`, `location_id`, `is_marketing`, `context_data` and `interaction`. Inside the service there is no common "message" type or channel interface. The email handler, SMS service and WhatsApp service have different shapes and different result types.

### Are templates managed centrally?

No. Message content comes from six separate mechanisms spread over four systems. See [20](20-communication-templates-deep-dive.md).

### Is consent checked through a shared service?

Partly. SMS and WhatsApp call `consent.Service.GetUserConsentStatus` (`communications/cmd/communications/internal/usecases/sendsms/service.go:L237-L260`, `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L673-L692`). Email uses a method on the member model (`communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L178-L187`). Push uses its own helper (`communications/cmd/communications/internal/usecases/sendpush/service.go:L294-L314`). `automations` uses the shared consent-status endpoint before publishing: for marketing messages on all four channels, and for transactional messages on SMS and WhatsApp.

### Do channels share message history?

No. Each channel records differently, and one (WhatsApp) records nothing but a counter. The only cross-channel record is the *interaction* written to the Core API lead timeline after a successful send (`communications/cmd/communications/internal/interaction/client.go:L18`).

### Are provider integrations centralised?

Sending is. Provisioning is not: Twilio account and sender setup exists in both `communications` and `gopkg` (Desk). See [09](09-provider-integrations.md).

### Are there shared queues or event buses?

Yes. Four SNS topics carry everything: a commands topic, a general events topic, a webhooks topic and a device-registration topic. See [15](15-cross-repository-dependencies.md).

### Are communications initiated from common events?

Not in the analysed code. `automations` reacts to its own triggers and to events from other domains, then issues commands. The shared contract shows a separate service, `notifier-pusher`, subscribed to dozens of booking and membership events; that service was not provided. See [17](17-unknowns-and-gaps.md).

### Are tenant settings reused across channels?

The location record is shared by all channels (name, email, country, corporate ID, timezone, namespace, SMS feature flag). Channel settings are separate: `message_configs` for SMS, hardcoded corporate branches for email, client bundles for push, GymSales status and `message_allowances` for WhatsApp. See [10](10-tenant-configuration.md).

## Architectural decisions visible in code

| Decision | Where it shows | Consequence |
|---|---|---|
| Commands carry identifiers, not contact details | Command schemas in `communications/vendor/github.com/glofoxinc/message-libs-go/messages/communications/sendSMSV1.go:L1` | Recipient data is always fresh, and every send depends on a Core API call |
| Fan out one command per recipient at the API edge | `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L47-L73` | Simple handlers; bulk sends become many queue messages |
| Topic plus filtered queue per channel | `communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L55-L117` (local definition) | Channels are separated at the queue. They still share the same consumer containers, which scale on the email queue only |
| Read other services' MongoDB databases directly | `communications/cmd/communications/main.go:L139-L148` | Fewer network calls; schema coupling to Core API and Desk |
| Per-location Twilio sub-account with credentials in the tenant document | `communications/cmd/communications/internal/model/configuration.go:L46-L54` | Strong tenant isolation at the provider; provider secrets at rest in the application database |
| Core-API-parity routes inside `communications` | `communications/cmd/communications/internal/usecases/messages/apihandler.go:L29-L51` | Lets traffic move off the monolith without client changes |
| Keep legacy consent format alive | `v2_consent` on every channel: `communications/cmd/communications/internal/model/user_consent.go:L11-L14` | Older clients keep working; two representations must stay in step |

## Related documents

- Topic, queue and event tables: [15](15-cross-repository-dependencies.md)
- All five cross-capability diagrams: [16](16-architecture-diagrams.md)
- Failure behaviour of the pattern: [12](12-reliability-and-error-handling.md)
