# 02 — Overall architecture

**Update of 18 December 2026.** The first version described five repositories. Eight more have been read since, and the WhatsApp path of GymSales. The send pattern below is unchanged. What changed is the edge of the picture: where client calls enter (gateways), who else publishes commands (`users`, `auth-v2`), who else delivers (`notifier-pusher`, for the older SMS path), who decides the recipients of a campaign (`member-aggregate`) and what the queues do with a failing command. Sections marked "18 Dec" carry the changes; the detail is in documents [24](24-messaging-infrastructure-and-alerting.md) to [28](28-gymsales-side-of-whatsapp.md).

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
| 5. Provider | SendGrid | Twilio | GymSales, which sends through Twilio (18 Dec) | Publishes a second event; `push-notifications` calls FCM and APNs |
| 6. Record | `email_messages` for four source types only | `message_transactions`, `message_credit_audits` | `message_usage_counters` only | `push_notifications` feed, `logs` |
| 7. Callbacks | SendGrid events → SNS → `communications-reports` | Twilio status and inbound webhooks | GymSales inbound webhook (consent keywords only) | None. FCM and APNs responses are synchronous |

Evidence for each cell is in the channel deep dives: [03](03-sms-deep-dive.md), [04](04-email-deep-dive.md), [05](05-push-notifications-deep-dive.md), [06](06-whatsapp-deep-dive.md).

**Stage 3 in numbers (18 Dec).** Every `communications` queue lets a command be received twice. The consumers hide a failed command for about two minutes before the second attempt. After the second failure the command moves to a dead-letter queue, where it stays for 14 days. No code that reads or replays a `communications` dead-letter queue was found. Six of the nine `communications` queues have alarms; the WhatsApp, email-to-address and new-member queues have none ([24](24-messaging-infrastructure-and-alerting.md), sections D and H).

**One path does not follow this pattern (18 Dec).** The older SMS path starts in Horus, travels as an event that carries phone numbers and text, and is sent by `notifier-pusher` through a different Twilio product. It is deployed and routed in production ([26](26-notifier-pusher-and-horus-sms.md), section D).

## Runtime topology

| Deployable | Image | Role | Evidence |
|---|---|---|---|
| `communications-service` | `communications` | HTTP API. Consumers are also enabled in every environment file | `communications/.circleci/deployment-config/communications/platform.tfvars:L4-L9` and `communications/.circleci/deployment-config/communications/platform.tfvars:L33-L34` |
| `communications-consumer-service` | `communications` (same image) | Queue consumers, scaled on the depth of the email queue | `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L4-L18` |
| `push-notifications-service` | `push-notifications` | Device registration API, legacy push routes, FCM and APNs delivery | `communications/cmd/push-notifications/main.go:L45-L173` |
| `communications-reports` | `communications-reports` | Email insights API and event ingestion | `communications/cmd/communications-reports/main.go:L40` |
| `automations` plus scheduler variants | automations | Workflows, schedulers, listeners, gated by properties. What it decides before a send is requested is in [23](23-automations-send-decisions.md) | `automations/src/main/resources/application.properties:L178-L181` |
| `horus` | horus | Legacy SMS and reports | `horus/.circleci/deployment-config/horus/platform.tfvars:L1` |
| `users-service`, `users-standard-consumer-service` (18 Dec) | users | Registration, password reset, member data; the consumer stores a member's device | `users/.circleci/deployment-config/users/platform.tfvars:L4-L9`, `users/.circleci/deployment-config/users-standard-consumer/platform.tfvars:L4-L9` |
| `auth-v2` (18 Dec) | auth-v2 | Sign-in codes, verification codes and the password-changed notice, as email commands | `auth-v2/.circleci/deployment-config/auth-v2/platform.tfvars:L14`, `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48` |
| `member-aggregate`, `audiences` (18 Dec) | member-aggregate | Turns an audience into a list of members for `automations` | `member-aggregate/.circleci/deployment-config/member-aggregate/platform.tfvars:L4-L9`, `member-aggregate/cmd/member-aggregate/usecase/users_finder.go:L45-L75` |
| `notifier-pusher`: triage, default and integration runtimes (18 Dec) | notifier-pusher, one image started with different runtime names | Passes events to partners, a mailing-list provider and GymSales; sends the SMS of the older Horus path | `glofox/packages/notifier-pusher/src/services.ts:L102-L111`, `glofox/.circleci/deployment-config/notifier-pusher-triage/platform.tfvars:L5-L6`, `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L5-L6` |

The variable files describe container services with `awsvpc` networking and a Fargate flag, in AWS region `eu-west-1`. The Terraform modules that interpret them are not in these repositories, so the meaning of individual flags (for example `ecs_service_enable = 0`) could not be established. Confidence: PARTIALLY VERIFIED.

One observation worth confirming with the owning team: the consumer switch `COMMUNICATIONS_CONSUMERS_ENABLED` is `true` in the variable files of **both** the API service and the consumer service in all seven environments. If both run in production, queue messages are consumed by API containers as well as consumer containers. The code default is also "enabled": `communications/cmd/communications/internal/runtimeflags/flags.go:L8-L18`.

## How the pieces connect

### Where do client calls enter? (18 Dec)

Through a front door and then one of two gateway layers. A public HTTP gateway forwards fixed prefixes, `/communications/v1` and `/communications/v2` among them, straight to the service. Three routing gateways hold a table of several hundred path patterns and send each to a named backend. Neither layer authenticates a user: the routing gateways check a header that proves the call came through the front door, and every service checks tokens itself. The route table also decides which implementation answers a path. In production, message templates, consent, registration and staff group push still go to the Core API, although newer implementations exist. See [25](25-gateway-routing-and-exposure.md).

### Is there a centralised notification service?

Yes for delivery, no for orchestration. `communications` is the only code in the first five repositories that calls SendGrid's HTTP send API, Twilio's message API or GymSales. Two exceptions are known: the Core API's SMTP fallback for transactional email (see [04](04-email-deep-dive.md), section C.6) and, found on 18 December, the Twilio runtime of `notifier-pusher`, which sends the SMS of the older Horus path through Twilio Notify ([26](26-notifier-pusher-and-horus-sms.md)). So delivery is centralised for email, push and WhatsApp and split in two for SMS. There is no single component that receives a business event and chooses a channel. Channel choice is made upstream: an automation action is configured with a channel, and the executor factory dispatches on it (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L50-L63`). There is no fallback from one channel to another.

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

Sending is, for email, push and WhatsApp. SMS has two senders (18 Dec): `communications` and `notifier-pusher`. Provisioning is not centralised: Twilio account and sender setup exists in both `communications` and `gopkg` (Desk). WhatsApp numbers and templates are set up in GymSales, another product. See [09](09-provider-integrations.md).

### Are there shared queues or event buses?

Yes. Four SNS topics carry the commands and events described in this package: a commands topic, a general events topic, a webhooks topic and a device-registration topic. See [15](15-cross-repository-dependencies.md). The infrastructure definition read on 18 December shows the platform has more topics than these four (`notifier-pusher` alone reads from eight) and gives the subscription of every queue: [24](24-messaging-infrastructure-and-alerting.md).

### Are communications initiated from common events?

Mostly not. `automations` reacts to its own triggers and to events from other domains, then issues commands. The Core API starts transactional messages from its own code ([04](04-email-deep-dive.md), section C.7). One event starts a message in `communications` directly: `NEW_MEMBER_ADDED` produces the welcome email.

The first version of this package suspected that `notifier-pusher`, which subscribes to dozens of booking and membership events, turned them into member notifications. It was read on 18 December and it does not. It passes those events to partners, a mailing-list provider and GymSales, and it sends the SMS of the Horus path. See [26](26-notifier-pusher-and-horus-sms.md).

### Are tenant settings reused across channels?

The location record is shared by all channels (name, email, country, corporate ID, timezone, namespace, SMS feature flag). Channel settings are separate: `message_configs` for SMS, hardcoded corporate branches for email, client bundles for push, GymSales status and `message_allowances` for WhatsApp. See [10](10-tenant-configuration.md).

## Architectural decisions visible in code

| Decision | Where it shows | Consequence |
|---|---|---|
| Commands carry identifiers, not contact details | Command schemas in `communications/vendor/github.com/glofoxinc/message-libs-go/messages/communications/sendSMSV1.go:L1` | Recipient data is always fresh, and every send depends on a Core API call |
| Fan out one command per recipient at the API edge | `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L47-L73` | Simple handlers; bulk sends become many queue messages |
| Topic plus filtered queue per channel | `gf-app-infra/modules.tf:L2235-L2372` (infrastructure definition, read 18 Dec); `communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L55-L117` (local definition) | Channels are separated at the queue. They still share the same consumer containers, which scale on the email queue only |
| Two receives, then a dead-letter queue, for every queue that does not say otherwise (18 Dec) | `gf-app-infra/modules/sqs/variables.tf:L47-L63`, `gf-app-infra/modules/sqs/main.tf:L4-L28` | A failing command gets one more attempt about two minutes later. An outage longer than that sends commands to the dead-letter queue, and no replay tool for the `communications` queues was found |
| A separate queue for high-priority email, selected by a message attribute (18 Dec) | `gf-app-infra/modules.tf:L2274-L2284`, `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48` | Sign-in codes do not wait behind a campaign. Only `auth-v2` uses it |
| Read other services' MongoDB databases directly | `communications/cmd/communications/main.go:L139-L148` | Fewer network calls; schema coupling to Core API and Desk |
| Per-location Twilio sub-account with credentials in the tenant document | `communications/cmd/communications/internal/model/configuration.go:L46-L54` | Strong tenant isolation at the provider; provider secrets at rest in the application database |
| Core-API-parity routes inside `communications` | `communications/cmd/communications/internal/usecases/messages/apihandler.go:L29-L51` | Lets traffic move off the monolith without client changes. The route tables show how far the move has gone: announcements yes; message templates, consent and group push not yet in production ([25](25-gateway-routing-and-exposure.md), section D) |
| Keep legacy consent format alive | `v2_consent` on every channel: `communications/cmd/communications/internal/model/user_consent.go:L11-L14` | Older clients keep working; two representations must stay in step |

## Related documents

- Topic, queue and event tables: [15](15-cross-repository-dependencies.md)
- All five cross-capability diagrams: [16](16-architecture-diagrams.md)
- Failure behaviour of the pattern: [12](12-reliability-and-error-handling.md)
- Queues, topics, databases and alarms as defined in infrastructure: [24](24-messaging-infrastructure-and-alerting.md)
- Gateways and which implementation gets production traffic: [25](25-gateway-routing-and-exposure.md)
- `notifier-pusher` and the older SMS path: [26](26-notifier-pusher-and-horus-sms.md)
- `users`, `auth-v2`, audiences: [27](27-users-auth-and-audience-services.md)
- The GymSales side of WhatsApp: [28](28-gymsales-side-of-whatsapp.md)
