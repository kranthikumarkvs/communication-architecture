# 18 — Developer knowledge-transfer guide

For someone who has never seen Glofox and needs to understand the communication architecture well enough to explain it to another engineering team. Read this document on its own first; follow the links when you need depth.

Every statement here is backed by a deep dive, and the deep dives carry the source references. Where this guide cites code directly, the format is the same as everywhere else in the package.

## Contents

1. The short explanation
2. The twelve questions
3. Architecture walkthrough
4. Capability by capability
5. Three workflows traced through code
6. Terminology
7. Architectural decisions visible in code
8. Repository reading order
9. Troubleshooting scenarios
10. Frequently asked questions
11. A 30-minute walkthrough agenda
12. Presenter's cheat sheet

---

## 1. The short explanation

Glofox is software for gyms and studios. A gym is a **location**. Its customers are **members**. The gym's employees are **staff**. Glofox sends messages to members on behalf of locations over four channels: SMS, email, push notifications and WhatsApp.

Think of a postal sorting office.

- **Someone decides to send.** A staff member clicks "send" in the dashboard, or an automation rule fires ("three days after joining, send a welcome text"), or another part of the platform needs a receipt emailed.
- **They drop a slip in a chute.** The slip says "send this text to member 123 at location 456". It carries IDs and content, not a phone number or email address. The chute is a message bus.
- **A sorter picks up the slip.** The sorter looks up the member, checks whether the member agreed to receive this kind of message, checks that the location is set up and has credit, then hands the message to a courier.
- **A courier delivers.** Twilio for SMS, SendGrid for email, Apple and Google for push, and another ABC product called GymSales for WhatsApp.
- **The courier reports back.** Delivery receipts and replies come back in through webhooks.

The sorting office is one Go repository, `communications`. The people who decide to send are mostly `automations` (Java) and the old monolith, `api` (PHP). Two more repositories hold older or supporting pieces: `horus` (TypeScript) and `gopkg` (Go).

**Five things to remember.**

1. Sending is asynchronous. An API that says "OK" has queued the message, not sent it.
2. Commands carry member and location IDs. `communications` looks up contact details and consent itself.
3. One provider per channel. No fallback provider.
4. Consent lives in two databases and is checked differently by each channel.
5. Older code paths still exist beside the new ones. Not everything goes through `communications`.

---

## 2. The twelve questions

### Q1. What communication capabilities exist?

| Capability | Status in code | Deep dive |
|---|---|---|
| SMS: send, credits, delivery receipts, two-way replies, sender registration | CONFIRMED | [03](03-sms-deep-dive.md) |
| Email: send, attachments, unsubscribe, delivery and engagement events, insights | CONFIRMED | [04](04-email-deep-dive.md) |
| Push: device registration, delivery to iOS and Android, in-app feed, delivery log | CONFIRMED | [05](05-push-notifications-deep-dive.md) |
| WhatsApp: send text or template, conversations, monthly allowance | CONFIRMED on the Glofox side; provider side not visible | [06](06-whatsapp-deep-dive.md) |
| Consent management: schemas, purposes, history, send-time checks | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| Communication preferences: unsubscribe, reply keywords | CONFIRMED; quiet hours and frequency caps NOT FOUND | [08](08-communication-preferences.md) |
| Templates | CONFIRMED, as six separate mechanisms | [20](20-communication-templates-deep-dive.md) |
| Content moderation, in-app announcements, email design editor | CONFIRMED as supporting features | [22](22-announcements-and-supporting-capabilities.md) |
| Phone calls | NOT FOUND as a sending channel. "phone_call" exists only as a consent channel |  |

### Q2. How are the repositories organised?

| Repository | Language | Role in communications |
|---|---|---|
| `communications` | Go | The delivery platform. Three deployable binaries: `communications` (API and queue consumers), `push-notifications`, `communications-reports` |
| `automations` | Java | Decides when to send for workflows and campaigns; publishes commands |
| `api` | PHP | The original monolith. Owns members, locations and the consent endpoint. Publishes transactional email. Keeps legacy routes |
| `horus` | TypeScript | Older SMS API, credit top-ups and SMS reports |
| `gopkg` | Go | A monorepo of internal services. `desk` is the internal support tool used to set up SMS |

Detail: [01](01-repository-inventory.md).

### Q3. How does a communication request originate?

Four ways.

1. **Staff action.** The dashboard calls a `communications` HTTP endpoint such as `POST /communications/v1/sms/send`. The endpoint publishes one command per recipient. `communications/cmd/communications/internal/usecases/sendsms/apihandler.go:L37-L43`
2. **Automation.** A scheduler or event in `automations` runs an action executor, which publishes a command. `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L37-L63`
3. **Another service.** The Core API publishes an email command when it needs to send a receipt or similar. `api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L43-L75`
4. **Older event-style paths.** Horus publishes an `SMS_TRIGGERED` event; several publishers emit `MOBILE_NOTIFICATION_INITIATED` for push. These carry phone numbers or device tokens directly.

A fifth probable source, the `notifier-pusher` service, was not provided. See [17 §1](17-unknowns-and-gaps.md).

### Q4. How is the appropriate channel selected?

The sender chooses. There is no component that picks a channel for a message, no channel fallback and no "preferred channel" per member.

- A staff user picks the channel by using that channel's screen.
- In `automations`, each action has a type and a channel, and a factory maps them to an executor. `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L37-L63`
- On the bus, each channel has its own command name and its own queue, so a command can only ever reach its own channel's consumer. See [15](15-cross-repository-dependencies.md), section 4.

### Q5. How is consent evaluated?

Differently per channel. This is the part most likely to surprise an audience.

| Channel | Marketing message | Transactional message |
|---|---|---|
| Email | Member's email consent flag, else the older `receive_marketing` flag | Not checked |
| SMS | Consent resolver: merges two stores and applies the location's schema | Depends on schema and sender type |
| WhatsApp | Consent resolver | Consent resolver |
| Push | Either `receive_marketing` or the push consent flag | Not checked |

On top of that, `automations` asks `communications` for consent status before it publishes, and refuses to send if the call fails. Detail: [07](07-consent-management-deep-dive.md), section C.2.

The message's sender declares whether it is marketing (`is_marketing`). Nothing verifies that claim.

### Q6. How is a provider selected?

There is one provider per channel, so "selection" means choosing the **account and sender** inside that provider.

- **SMS:** the location's own Twilio sub-account, and within it the marketing, transactional or mixed messaging service. `communications/cmd/communications/internal/usecases/messageconfiguration/res.go:L53-L65`
- **Email:** a SendGrid sub-user chosen by environment, sender type and a short hardcoded list of corporate customers. `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210`
- **Push:** APNs or FCM by token length; for APNs, the certificate for the app's namespace or bundle. `communications/cmd/push-notifications/usecases/notification/consumer.go:L162-L257`
- **WhatsApp:** always GymSales.

Detail and a decision diagram: [09](09-provider-integrations.md), [16](16-architecture-diagrams.md) section 3.

### Q7. How is a message constructed and delivered?

Using SMS as the example (`communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198`):

1. Load the location; SMS must be enabled.
2. Load the location's Twilio configuration.
3. Check consent.
4. Load the member; validate the phone number against the location's country.
5. Append the opt-out or standard-rates wording.
6. Count message segments; one credit per segment.
7. Debit credits atomically; write a ledger row.
8. Call Twilio with a status-callback URL.
9. Store the transaction; write an interaction on the member.

Email, push and WhatsApp follow the same shape with different steps. Content is either supplied complete in the command (most cases) or rendered from a template (see [20](20-communication-templates-deep-dive.md)).

### Q8. How are delivery results processed?

| Channel | What comes back | What Glofox does with it |
|---|---|---|
| SMS | Twilio status callback per message | Stores the raw callback; on "delivered" updates the conversation's latest message. `communications/cmd/communications/internal/usecases/webhook/sms_callback/service.go:L38-L73` |
| Email | SendGrid event batches | For campaign email only: verifies, republishes, stores in MySQL, serves insights. `communications/cmd/communications/internal/usecases/webhook/service.go:L52-L115` |
| Push | Synchronous response from FCM and APNs | Stores per-device feedback in a log document. `communications/cmd/push-notifications/usecases/notification/consumer.go:L507-L514` |
| WhatsApp | Only whether GymSales stored the message | Nothing further. No delivery or read status |

Bounces, spam complaints and dead push tokens are recorded but do not change consent or suppress future sends.

### Q9. Where is communication data stored?

Four MongoDB databases and one MySQL schema. The important point is that the "Core DB" belongs to the monolith but is opened directly by `communications`, `push-notifications` and Horus. Detail and entity diagrams: [11](11-data-storage-and-models.md).

### Q10. How are failures handled?

A handler that returns an error leaves the command on the queue; it comes back two minutes later and is tried again. Nothing limits the attempts in code; the queue's own settings do, and those were not provided. Nothing deduplicates, so an error after the provider accepted a message can send it twice. Several "not sent" outcomes (no consent, blocked domain, provider 4xx) leave no record. Full catalogue: [12](12-reliability-and-error-handling.md).

### Q11. How can developers troubleshoot issues?

Start from an identifier: SMS `request_id`, push `notification_id`, or the request ID header. Look in the per-channel record collections, then traces in Honeycomb filtered by location or request. Step-by-step lists per symptom: [13](13-observability-and-operations.md), section 6.

### Q12. Which repositories should developers explore first?

`communications` first, then `automations`, then the consent and transactional parts of `api`. Section 8 below gives the exact files.

---

## 3. Architecture walkthrough

Use the overall diagram in [16](16-architecture-diagrams.md), section 1, and walk it in this order.

**Step 1: the bus.** One SNS topic for commands. One SQS queue per channel, each subscribed to the topic with a filter on the command name. Queue and command names are generated from a shared contract library, so every service agrees on them. `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_push.go:L24-L47`

**Step 2: the consumers.** All in the `communications` binary, started together when a runtime flag is on. `communications/cmd/communications/main.go:L406-L417`. Each consumer wraps a handler; each handler follows "look up, check, send, record".

**Step 3: the API.** The same binary also serves HTTP: staff send endpoints, consent endpoints, conversations, provider webhooks, unsubscribe. Staff send endpoints do not send; they publish to the bus. `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L34-L43`

**Step 4: the two satellite binaries.** `push-notifications` owns the provider side of push and consumes a platform event rather than a command. `communications-reports` consumes normalised provider events and serves email insights.

**Step 5: the dependencies going the other way.** `communications` cannot do anything without the Core API: it fetches the member and location for every send, and writes consent and interactions through it. `communications/cmd/communications/internal/member/client.go:L59-L123`

**Step 6: the feedback loops.** Twilio, SendGrid and GymSales call back into the `communications` API. `communications/cmd/communications/internal/usecases/webhook/handler.go:L106-L117`

**Step 7: what is not on the new path.** Horus still has SMS endpoints. The Core API still has an email fallback, a Twilio webhook and push routes. Desk has its own Twilio client for provisioning. Draw these last, as dotted lines, and say plainly that their traffic share is unknown.

---

## 4. Capability by capability

| | SMS | Email | Push | WhatsApp |
|---|---|---|---|---|
| Staff entry point | `POST /communications/v1/sms/send` | `POST /communications/v1/emails/send` | Group-messages route on `push-notifications` | `POST /communications/v1/whatsapp/send` |
| Command | `SendSMSV1` | `SendEmailV1` | `SEND_PUSH`, then event `MOBILE_NOTIFICATION_INITIATED` | `SEND_WHATSAPP` |
| Core function | `SendSMS` | `Handle` in sendmail | `SendPush`, then `Handle` in the notifications consumer | `SendWhatsApp` |
| Provider | Twilio | SendGrid | FCM, APNs | GymSales |
| Tenant setup | Sub-account and messaging services per location | Shared sub-user; own domain only for hardcoded corporate customers | Certificate per app; one Firebase project | Enabled in GymSales |
| Usage control | Prepaid credits | None | None | Monthly allowance, optional unlimited overage |
| Outbound record | Every attempt | Four staff source types only | Log per send per platform | None |
| Delivery status | Raw callbacks stored | Campaign mail only | Per-device provider feedback | None |
| Inbound | Stored; keywords change consent | Mail-to unsubscribe only | — | Keywords change consent; content not stored |
| Biggest caveat | Duplicate send and double debit on certain failures | API says OK even if queuing failed | Provider failures never retried | Everything behind GymSales is invisible |

Source lines for each cell are in the matching deep dive.

---

## 5. Three workflows traced through code

### 5.1 A staff member sends a marketing SMS to two members

| # | What happens | Where |
|---|---|---|
| 1 | Dashboard posts user IDs, content and `is_marketing=true` | `communications/cmd/communications/internal/usecases/sendsms/apihandler.go:L56-L85` |
| 2 | Middleware checks the staff role and that the location in the body is the caller's own | `communications/pkg/http/middleware/authorization.go:L145-L195` |
| 3 | Two `SendSMSV1` commands are published, sharing one request ID | `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L47-L73` |
| 4 | The SMS consumer receives each command | `communications/cmd/communications/internal/queue/smsconsumer.go:L50-L82` |
| 5 | Handler validates required fields | `communications/cmd/communications/internal/usecases/sendsms/handler.go:L80-L101` |
| 6 | Service runs the nine steps in Q7 | `communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198` |
| 7 | Twilio later posts a status callback; signature is checked; the raw status is stored | `communications/cmd/communications/internal/usecases/webhook/handler.go:L215-L270` |

What to point out: the member with no marketing consent is silently skipped at step 6, and the staff user is not told.

### 5.2 An automation sends a campaign email and the open is recorded

| # | What happens | Where |
|---|---|---|
| 1 | A scheduler picks up due campaign messages | `automations/interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/campaigns/CampaignMessageExecutionScheduler.java:L34-L35` |
| 2 | The email executor checks marketing consent through `communications` | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BaseEmailActionExecutor.java:L82-L83` |
| 3 | It renders the design, adds an unsubscribe link and builds context data naming the campaign and environment | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/ContextDataGenerator.java:L28-L66` |
| 4 | It publishes `SendEmailV1` | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java:L47-L81` |
| 5 | `communications` looks up the member, checks consent again, picks the SendGrid sub-user and sends with context data as custom arguments | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L76-L134` |
| 6 | SendGrid posts an "open" event; `communications` keeps it because origin is campaign and environment matches, verifies the signature and republishes | `communications/cmd/communications/internal/usecases/webhook/payload.go:L49-L91` |
| 7 | `communications-reports` stores it in MySQL unless the event ID is already there | `communications/cmd/communications-reports/internal/usecases/webhook/handler.go:L111-L131` |
| 8 | The dashboard reads metrics from the insights API | `communications/cmd/communications-reports/internal/usecases/insight/handler.go:L45-L61` |

What to point out: consent is checked twice, in two services; and the reporting loop depends on context data that `automations` writes and `communications` reads, a contract that is not in the shared library.

### 5.3 A member replies STOP to a marketing text

| # | What happens | Where |
|---|---|---|
| 1 | Twilio posts the inbound message to the location's inbound URL | `communications/cmd/communications/internal/usecases/webhook/handler.go:L285-L362` |
| 2 | The signature is checked in the production environment | `communications/cmd/communications/internal/usecases/webhook/auth.go:L119-L129` |
| 3 | The member is found by phone number and location | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L160-L173` |
| 4 | The upper-cased body matches an opt-out keyword | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L248-L258` |
| 5 | The receiving messaging service was the marketing one, so the marketing purpose is the one to change | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/sms_consent.go:L38-L80` |
| 6 | `communications` calls the Core API consent endpoint | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/sms_consent.go:L20-L36` |
| 7 | The Core API calls back into `communications` to resolve and store purposes, then stores its own flag | `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L75-L109` |

What to point out: the round trip `communications` → Core API → `communications`. It works, but it shows where the consent boundary really sits.

---

## 6. Terminology

| Term | Meaning |
|---|---|
| Location, branch, studio | One gym site. The main tenant unit. "Branch" is the older word in code |
| Namespace | A brand grouping of locations; decides which mobile app a member uses |
| Corporate ID | Identifier of a franchise or multi-site customer |
| Member, lead, staff | People stored in the `users` collection with different types |
| Core API | The PHP monolith in the `api` repository |
| Desk | Internal support and onboarding tool; back end in `gopkg` |
| Horus | TypeScript service with reports and the older SMS API |
| Command | A message that asks for something to be done, for example `SendSMSV1` |
| Event | A message that says something happened, for example `CONSENT_UPDATED` |
| Commands topic | The SNS topic all send commands are published to |
| Sub-user (SendGrid) | A separate sending identity inside one SendGrid account |
| Sub-account (Twilio) | A separate Twilio account under a parent; one per location |
| Messaging service (Twilio) | A pool of senders with shared settings; Glofox creates marketing, transactional or mixed ones |
| Mixed, split | One consent and sender for both purposes, versus separate ones for marketing and transactional |
| A2P 10DLC | US registration scheme for business texting from ordinary long numbers |
| Toll-free verification | Registration required to text from US and Canadian toll-free numbers |
| Alpha sender | A sender shown as a name rather than a number |
| Regulatory bundle | Documents Twilio needs to issue numbers in some countries |
| Bundle (push) | The identifier of a mobile app build |
| APNs, FCM | Apple and Google push delivery services |
| GymSales | Another ABC Fitness product; Glofox uses its API for WhatsApp |
| BeeFree | Embedded visual email editor |
| Iris | Internal feature-flag service |
| Consent schema | Per-location definition of channels, purposes, defaults and consent wording |
| Purpose | Marketing, transactional or mixed |
| `v2_consent`, `active` | The older single yes or no per channel, kept in step with purposes |
| `receive_marketing` | An even older single flag on the member |
| Interaction | A note on a member's timeline in the Core API; written for each send |
| Context data | Free-form key and value map on a command; carries campaign identifiers through to provider events |
| Sub-entity | The campaign message or trigger that caused a send |
| Soft skip | A handler acknowledges a command without sending and without error |
| Poison message | A command that fails every time it is retried |

---

## 7. Architectural decisions visible in code

Each is a decision someone made, inferred from what the code does. Reasons are not in the code and are not guessed here.

| # | Decision | Where you can see it | Consequence |
|---|---|---|---|
| 1 | Asynchronous commands over SNS and SQS for every send | `communications/cmd/communications/internal/queue/consumer.go:L40-L88` | Decoupled and scalable; no synchronous result for callers |
| 2 | Commands carry IDs, not contact details | `communications/vendor/github.com/glofoxinc/message-libs-go/messages/communications/sendSMSV1.go:L1-L40` | Contact data and consent resolved in one place; every send depends on the Core API |
| 3 | One Go binary for API and all consumers, switched by flags | `communications/cmd/communications/internal/runtimeflags/flags.go:L8-L30` | Simple to build; channels share capacity and failure domains |
| 4 | A generated, shared contract library | `communications/go.mod:L22` | Consistent names; `automations` is outside it |
| 5 | One Twilio sub-account per location | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L630-L647` | Isolation and per-location registration; many accounts to reconcile |
| 6 | Shared SendGrid sub-user for most customers | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210` | Simple; reputation is shared; custom domains need code |
| 7 | Consent modelled as channel by purpose with regional schemas, while keeping the older flag | `communications/cmd/communications/internal/model/consent_schema.go:L44-L61` | Flexible; two stores to keep in step |
| 8 | The Core API remains the write entry point for consent | `api/app/Config/routes/2.2/members.php:L33-L44` | One endpoint for all clients; circular dependency with `communications` |
| 9 | WhatsApp by reusing another product's integration | `communications/cmd/communications/internal/gymsales/client.go:L22-L28` | Fast to ship; no control over provider features |
| 10 | Push delivery kept as a separate service fed by a platform event | `communications/cmd/push-notifications/main.go:L144-L159` | Legacy publishers keep working; consent is decided before the event |
| 11 | Direct access to the monolith's database from newer services | `communications/cmd/communications/main.go:L267-L270` | Fewer HTTP calls; hidden coupling |
| 12 | Tenant exceptions written as code | [10](10-tenant-configuration.md), section 4 | Quick for the first few customers; each new one is a deployment |

---

## 8. Repository reading order

### First hour: `communications`

1. `communications/cmd/communications/main.go:L97-L160`: start-up and wiring. Read it top to bottom once; it is the map of the service.
2. `communications/cmd/communications/internal/queue/consumer.go:L40-L88`: how a consumer runs.
3. `communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198`: the clearest complete send path.
4. `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L155-L221`: email decisions.
5. `communications/cmd/communications/internal/usecases/consent/consent_status_resolver.go:L104-L166`: consent rules.
6. `communications/cmd/communications/internal/usecases/webhook/handler.go:L106-L117`: every inbound provider route.

### Second hour: the edges

7. `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_email.go:L24-L47`: what the contract library looks like.
8. `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L37-L63`, then one executor.
9. `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java:L47-L81`: how commands leave `automations`.
10. `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L75-L109`: the Core API side of consent.
11. `api/app/Glofox/Domain/Transactional/Sender.php:L41-L110`: transactional email and its fallback.

### When you need them

12. `communications/cmd/push-notifications/usecases/notification/consumer.go:L78-L153`: push delivery.
13. `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L233-L272`: SMS provisioning.
14. `horus/app/src/messages/services/messageService.ts:L77-L113`: the older SMS path.
15. `gopkg/cmd/desk/usecases/sms/http.go:L38-L110`: what support staff can do.

Skip on first reading: `communications/vendor/` other than the contract library, generated mocks, Swagger output, and the `semantic-index` folders.

---

## 9. Troubleshooting scenarios

Short versions. Full step lists are in [13](13-observability-and-operations.md), section 6.

| Symptom | First place to look | Most common explanations visible in code |
|---|---|---|
| SMS not received | `message_transactions` by request ID | No consent (no record), no credit, invalid phone, incomplete SMS configuration |
| SMS sent twice or credits debited twice | `message_credit_audits` by request ID | Retry after a failure late in the send path |
| Email not received | `email_messages` for staff sends; logs otherwise | No marketing consent, blocked domain, recipient not found |
| Email insights empty | Is it a campaign email? | Events are kept only when origin is campaign and the environment matches |
| Push not received | Pusher `logs` by notification ID | No device on the member, dead token, expired APNs certificate |
| WhatsApp not received | "whatsapp send skipped" log lines | Not in schema, allowance used, provider rejected with 4xx |
| Opt-out not honoured | Member's consent flags | Message sent as transactional; `receive_marketing` still true for push |
| Queue backlog | Repeating handler errors | A poison command; autoscaling only follows the email queue |

---

## 10. Frequently asked questions

**Is there one service that sends everything?**
Mostly. `communications` sends SMS, email and WhatsApp and decides push eligibility. `push-notifications` talks to Apple and Google. Older paths in Horus and the Core API also exist.

**Does a 200 from a send endpoint mean the message was sent?**
No. It means commands were queued. For email it does not even guarantee that; a publish failure is logged and the response is still 200. `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L79-L88`

**Can a message be delivered twice?**
Yes. There is no deduplication. See [12](12-reliability-and-error-handling.md).

**Where is the member's phone number or email taken from?**
The Core API member record, fetched at send time. SMS uses a specific normalised field. `communications/cmd/communications/internal/usecases/sendsms/service.go:L298-L348`

**Who decides whether a message is marketing?**
The sender sets `is_marketing`. Nothing checks it.

**Is transactional mail affected by an unsubscribe?**
No. Unsubscribe sets email consent to false, and transactional email does not check consent.

**Can a location use its own email domain?**
Only if engineering adds it. Three corporate customers are in code. `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L20-L40`

**Can a location choose its SMS sender?**
The sender type is set during provisioning in Desk and depends on country rules. `gopkg/pkg/clients/sms/domain/sms-config.go:L36-L60`

**Is there rate limiting or quiet hours?**
Not found in the analysed repositories.

**How do I add a new merge tag?**
For automation email, in the `automations` token enum and its resolver. `communications` has a separate, smaller list. See [20](20-communication-templates-deep-dive.md).

**How do I test a webhook locally?**
Twilio signature checks are skipped outside the production environment name. For GymSales there is a signing tool. `communications/cmd/communications/commands/gymsales-webhook-signer/README.md:L1-L10`

**What happens to a command that always fails?**
It returns to the queue every two minutes. What stops it is queue configuration that is not in the repositories.

**Does WhatsApp go to Meta?**
Not from Glofox code. It goes to GymSales. What happens next is not visible.

**Which team owns this?**
`CODEOWNERS` assigns `communications`, `automations` and the communication parts of `api` to `@glofoxinc/connect`. `communications/CODEOWNERS:L1-L2`

**Is the platform compliant with regulation X?**
This analysis cannot say. It lists the controls that exist and the ones that were not found. See [14](14-security-and-compliance.md).

---

## 11. A 30-minute walkthrough agenda

Audience: engineers from another team. Goal: they can draw the architecture afterwards and know where the risks are.

| Time | Topic | Show | Say |
|---|---|---|---|
| 0:00–0:03 | Why we are here | Capability table from [00](00-executive-summary.md) | Four channels, consent and templates. Five repositories. What is and is not in scope |
| 0:03–0:08 | The one pattern | Overall diagram, [16](16-architecture-diagrams.md) section 1 | Initiator, command, queue, consumer, provider, webhook. IDs not contact details. Asynchronous |
| 0:08–0:13 | One send end to end | SMS sequence diagram, [03](03-sms-deep-dive.md) section D | The nine steps. Credits. Where it can skip silently. Where it can duplicate |
| 0:13–0:17 | How the other channels differ | Table in section 4 of this guide | Email sub-users and events; push split across two services; WhatsApp through GymSales |
| 0:17–0:22 | Consent | Consent diagram, [16](16-architecture-diagrams.md) section 4 | One write endpoint, two stores, four different read rules. Schemas by country |
| 0:22–0:25 | Tenancy and providers | Channel-to-provider diagram, [16](16-architecture-diagrams.md) section 3 | Sub-account per location for SMS; shared sub-user for email; customer exceptions in code |
| 0:25–0:28 | Reliability and risk | Loss and duplication diagram, [12](12-reliability-and-error-handling.md) section 5 | At-least-once, no dedupe, silent skips, unknown dead-letter setup. Personal data in logs |
| 0:28–0:30 | What we do not know | Summary table in [17](17-unknowns-and-gaps.md) | `notifier-pusher`, live SMS path, queue configuration, GymSales, volumes. Next steps |

If you only have ten minutes: rows 2, 5 and 8.

Likely questions and where the answers are: "what about retries?" → [12](12-reliability-and-error-handling.md) section 2; "where is X stored?" → [11](11-data-storage-and-models.md) section 2; "who calls whom?" → [15](15-cross-repository-dependencies.md) sections 5 and 6.

---

## 12. Presenter's cheat sheet

**Numbers that come from code.**

| Fact | Value | Evidence |
|---|---|---|
| Repositories analysed | 5 | [01](01-repository-inventory.md) |
| Deployable binaries in `communications` | 3 | [01](01-repository-inventory.md) |
| Queues consumed by `communications` | 8 | [15](15-cross-repository-dependencies.md) section 4 |
| Messages per receive, visibility timeout | 10, 120 seconds | `communications/cmd/communications/internal/queue/consumer.go:L13-L16` |
| Consent channels, purposes | 5, 3 | `communications/cmd/communications/internal/model/consent_schema.go:L12-L28` |
| Regional schema identifiers in code | 6 | `communications/cmd/communications/internal/usecases/consent/service.go:L105-L110` |
| SendGrid API keys, webhook keys in configuration | 6, 4 | `communications/cmd/communications/config/config.yaml:L28-L39` |
| Corporate customers with their own email domain in code | 3, one a placeholder | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L20-L40` |
| WhatsApp template variables | 3 | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L756-L763` |
| Push feed retention | 14 days, per code comment | `communications/cmd/push-notifications/interfaces/push_notifications_repository.go:L44-L46` |
| Feature flags in `communications` | 8 | `communications/pkg/flag/interfaces/flags.go:L8-L15` |

**Do not say.**

- "All communications go through the communications service." Legacy paths exist and their share is unknown.
- "Messages are delivered exactly once."
- "Consent is checked the same way everywhere."
- "The platform is compliant with …".
- Any volume, cost or customer count. None is in code.
- "WhatsApp uses Meta" or "uses Twilio". Not visible.

**Do say.**

- "This is what the code at these commits does." Commits are pinned in the [README](README.md).
- "This part could not be verified", with the section of [17](17-unknowns-and-gaps.md).
