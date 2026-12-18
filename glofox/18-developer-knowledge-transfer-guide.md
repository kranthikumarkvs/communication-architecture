# 18 — Developer knowledge-transfer guide

For someone who has never seen Glofox and needs to understand the communication architecture well enough to explain it to another engineering team. Read this document on its own first; follow the links when you need depth.

Every statement here is backed by a deep dive, and the deep dives carry the source references. Where this guide cites code directly, the format is the same as everywhere else in the package.

*Corrected on 17 December 2026. The first version wrongly said that no quiet hours existed and described coverage of the five repositories as complete. The changes are listed under Corrections in the [README](README.md).*

*Extended on 18 December 2026. Eight more Glofox repositories and the WhatsApp path of GymSales were read. This guide now includes what they showed: what a queue does with a failing command, how client calls are routed, who sends the older SMS path, who publishes the sign-in code email, how a campaign audience becomes a recipient list, and what happens to a WhatsApp message after Glofox hands it over. Additions are marked "18 Dec".*

*Extended again on 18 December 2026, in a second pass: in-app, chat, voice, video and form-related communication. The short answers are in Q1 and in the first three questions of section 10; the detail is in the deep dives [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md).*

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
- **A courier delivers.** Twilio for SMS, SendGrid for email, Apple and Google for push, and another ABC product called GymSales for WhatsApp. GymSales in turn hands the message to Twilio (18 Dec).
- **The courier reports back.** Delivery receipts and replies come back in through webhooks.

The sorting office is one Go repository, `communications`. The people who decide to send are mostly `automations` (Java) and the old monolith, `api` (PHP). Two more repositories hold older or supporting pieces: `horus` (TypeScript) and `gopkg` (Go).

Around the sorting office stand a few more buildings, read on 18 December 2026. A front desk decides which office a visitor is sent to (the gateways and their route table). Two small offices drop slips of their own: `users` for password resets and `auth-v2` for sign-in codes, which travel in a fast lane. An older side door still works: Horus takes an SMS request and `notifier-pusher` delivers it through a different Twilio product. And before a campaign, `member-aggregate` produces the list of members to write slips for.

**Seven things to remember.** The last two were added on 18 December 2026.

1. Sending is asynchronous. An API that says "OK" has queued the message, not sent it.
2. Commands carry member and location IDs. `communications` looks up contact details and consent itself.
3. One provider per channel. No fallback provider.
4. Consent lives in two databases and is checked differently by each channel.
5. Older code paths still exist beside the new ones. Not everything goes through `communications`.
6. A command that fails gets one more attempt about two minutes later. After that it is parked in a dead-letter queue for 14 days, and nothing was found that replays it.
7. The route table at the gateway decides which implementation is live. For several paths the newer code exists but production still sends the traffic to the Core API.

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
| Communication preferences: unsubscribe, reply keywords | CONFIRMED. Quiet hours only for event-driven automations. Frequency caps NOT FOUND | [08](08-communication-preferences.md), [23](23-automations-send-decisions.md) |
| Automation rules that decide whether and when a message is requested | CONFIRMED: recipient lists, size limits, duplicate guards, quiet hours | [23](23-automations-send-decisions.md) |
| Templates | CONFIRMED, as six separate mechanisms | [20](20-communication-templates-deep-dive.md) |
| Content moderation, in-app announcements, email design editor | CONFIRMED as supporting features | [22](22-announcements-and-supporting-capabilities.md) |
| Phone calls | NOT FOUND as a sending channel. "phone_call" is a consent channel; staff can log a call on a lead; an automation can create a call task for staff (second pass, 18 Dec) | [31](31-voice-deep-dive.md) |
| Chat (second pass, 18 Dec) | NOT FOUND as a channel. The staff conversation view is built from SMS and WhatsApp messages | [30](30-chat-deep-dive.md) |
| Video (second pass, 18 Dec) | An online class sends a join link by email; the service behind the link was not provided. No video calls or hosting found | [32](32-video-deep-dive.md) |
| Forms and documents (second pass, 18 Dec) | CONFIRMED: electronic agreements through a document provider with emails sent by Glofox, waivers and terms, registration questions, lead sources, a bot check, a cancellation-request email. No form builder or surveys found | [33](33-forms-deep-dive.md) |
| In-app (second pass, 18 Dec) | CONFIRMED: the notification feed, announcements, and staff tasks created by automations | [29](29-in-app-deep-dive.md) |

### Q2. How are the repositories organised?

| Repository | Language | Role in communications |
|---|---|---|
| `communications` | Go | The delivery platform. Three deployable binaries: `communications` (API and queue consumers), `push-notifications`, `communications-reports` |
| `automations` | Java | Decides when to send for workflows and campaigns; publishes commands |
| `api` | PHP | The original monolith. Owns members, locations and the consent endpoint. Publishes transactional email. Keeps legacy routes |
| `horus` | TypeScript | Older SMS API, credit top-ups and SMS reports |
| `gopkg` | Go | A monorepo of internal services. `desk` is the internal support tool used to set up SMS |
| `users` (18 Dec) | Go | Registration, password reset and member data. Publishes the password-reset email and the new-member event; stores the member's push device |
| `auth-v2` (18 Dec) | Go | Sign-in helpers. Publishes sign-in and verification code emails on the priority queue |
| `glofox` (18 Dec) | TypeScript | A monorepo. Its `notifier-pusher` package sends the SMS of the older Horus path and passes events to partners, a mailing-list provider and GymSales |
| `member-aggregate` (18 Dec) | Go | Turns a campaign audience into a list of members |
| `gf-app-infra`, `gf-cloudwatch-alarms` (18 Dec) | Terraform | Queues, topics, databases, buckets and alarms |
| `gf-routing-infra`, `gf-v3-infra` (18 Dec) | Terraform | The gateways and the table that says which service answers each path |
| `gymsales` (18 Dec; another product) | Ruby | The far side of WhatsApp. Only that path was read |

Detail: [01](01-repository-inventory.md).

### Q3. How does a communication request originate?

Four ways.

1. **Staff action.** The dashboard calls a `communications` HTTP endpoint such as `POST /communications/v1/sms/send`. The endpoint publishes one command per recipient. `communications/cmd/communications/internal/usecases/sendsms/apihandler.go:L37-L43`
2. **Automation.** A scheduler or event in `automations` runs an action executor, which publishes a command. `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L37-L63`
3. **Another service.** The Core API publishes an email command when it needs to send a receipt or similar. `api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L43-L75`
4. **Older event-style paths.** Horus publishes an `SMS_TRIGGERED` event; several publishers emit `MOBILE_NOTIFICATION_INITIATED` for push. These carry phone numbers or device tokens directly.

5. **Account events (18 Dec).** `users` publishes a command for the password-reset email and an event when a member is added, which makes `communications` send the welcome email. `auth-v2` publishes the sign-in code and verification code emails with a priority attribute. `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L215-L242`, `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48`

The first version expected a fifth source in `notifier-pusher`. It was read on 18 December and it does not originate member messages. It is the *sender* on the older path in item 4: it receives `SMS_TRIGGERED` and calls Twilio. See [26](26-notifier-pusher-and-horus-sms.md).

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
- **WhatsApp:** always GymSales. GymSales then sends through Twilio, from the location's WhatsApp number or a default number for the country (18 Dec). `gymsales/app/services/message_sender/whatsapp.rb:L20-L28`
- **SMS on the older Horus path (18 Dec):** `notifier-pusher` asks `communications` for the location's configuration and sends through that location's Twilio Notify service, or through default credentials of its own when the location has none. `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L123-L169`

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
| WhatsApp | Only whether GymSales stored the message | Nothing further in Glofox. GymSales records delivery and read status from Twilio; nothing brings it into Glofox at the analysed commit (18 Dec, [28](28-gymsales-side-of-whatsapp.md), section F) |
| SMS, older Horus path (18 Dec) | Twilio status callback to Horus | Horus stores the report. A failed provider call is reported to Horus by `notifier-pusher` so that credits are refunded. [26](26-notifier-pusher-and-horus-sms.md), section D |

Bounces, spam complaints and dead push tokens are recorded but do not change consent or suppress future sends.

### Q9. Where is communication data stored?

Four MongoDB databases and one MySQL schema. The important point is that the "Core DB" belongs to the monolith but is opened directly by `communications`, `push-notifications` and Horus. Detail and entity diagrams: [11](11-data-storage-and-models.md).

Added on 18 December: `users` and `notifier-pusher` open the Core DB too. Message content and contact details also sit, for a while, in the queues and dead-letter queues, and in production a copy of every command goes to a topic archive. Campaign audiences are computed from a separate copy of member data. WhatsApp message text is stored in GymSales, not in Glofox. [11](11-data-storage-and-models.md), section 1.1.

### Q10. How are failures handled?

A handler that returns an error leaves the command on the queue; it comes back two minutes later and is tried again. Nothing limits the attempts in code; the queue's own settings do. Those were read on 18 December: a command may be received twice, so there is exactly one retry, and then it moves to a dead-letter queue where it stays for 14 days. No tool that replays a `communications` dead-letter queue was found, and three of the nine queues have no alarm ([24](24-messaging-infrastructure-and-alerting.md)). Nothing in `communications` deduplicates, so an error after the provider accepted a message can send it twice. `automations` separately avoids requesting the same message twice for one trigger or campaign message ([23](23-automations-send-decisions.md)). Several "not sent" outcomes (no consent, blocked domain, provider 4xx) leave no record. Full catalogue: [12](12-reliability-and-error-handling.md).

### Q11. How can developers troubleshoot issues?

Start from an identifier: SMS `request_id`, push `notification_id`, or the request ID header. Look in the per-channel record collections, then traces in Honeycomb filtered by location or request. Step-by-step lists per symptom: [13](13-observability-and-operations.md), section 6. If a command failed and then seems to have vanished, look in the dead-letter queue of its channel; the naming rule is in [24](24-messaging-infrastructure-and-alerting.md), section C (18 Dec).

### Q12. Which repositories should developers explore first?

`communications` first, then `automations`, then the consent and transactional parts of `api`. Section 8 below gives the exact files. For questions about queues, alarms or which implementation is live, go straight to the two infrastructure files named in section 8 (18 Dec).

---

## 3. Architecture walkthrough

Use the overall diagram in [16](16-architecture-diagrams.md), section 1, and walk it in this order.

**Step 1: the bus.** One SNS topic for commands. One SQS queue per channel, each subscribed to the topic with a filter on the command name. Queue and command names are generated from a shared contract library, so every service agrees on them. `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_push.go:L24-L47`

**Step 2: the consumers.** All in the `communications` binary, started together when a runtime flag is on. `communications/cmd/communications/main.go:L406-L417`. Each consumer wraps a handler; each handler follows "look up, check, send, record".

**Step 3: the API.** The same binary also serves HTTP: staff send endpoints, consent endpoints, conversations, provider webhooks, unsubscribe. Staff send endpoints do not send; they publish to the bus. `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L34-L43`

**Step 4: the two satellite binaries.** `push-notifications` owns the provider side of push and consumes a platform event rather than a command. `communications-reports` consumes normalised provider events and serves email insights.

**Step 5: the dependencies going the other way.** `communications` cannot do anything without the Core API: it fetches the member and location for every send, and writes consent and interactions through it. `communications/cmd/communications/internal/member/client.go:L59-L123`

**Step 6: the feedback loops.** Twilio, SendGrid and GymSales call back into the `communications` API. `communications/cmd/communications/internal/usecases/webhook/handler.go:L106-L117`

**Step 7: what is not on the new path.** Horus still has SMS endpoints. The Core API still has an email fallback, a Twilio webhook and push routes. Desk has its own Twilio client for provisioning. Draw these last, and say plainly that their traffic share is unknown. Since 18 December one of them can be drawn as a solid line: Horus publishes an event, `notifier-pusher` consumes it and calls Twilio Notify. `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72`

**Step 8: the edge (18 Dec).** Put a gateway box between the clients and every service. Say two things about it: it does not check who the user is, and its route table decides which implementation answers a path. Then add the three small publishers and readers at the side: `users` and `auth-v2` publishing email commands, `member-aggregate` answering "who is in this audience". `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L253-L260`

**Step 9: what the queue does (18 Dec).** On every queue, write "2 receives, then dead-letter". It is the single most useful number for anyone reasoning about failure. `gf-app-infra/modules/sqs/variables.tf:L47-L63`

---

## 4. Capability by capability

| | SMS | Email | Push | WhatsApp |
|---|---|---|---|---|
| Staff entry point | `POST /communications/v1/sms/send` | `POST /communications/v1/emails/send` | Group-messages route on `push-notifications` | `POST /communications/v1/whatsapp/send` |
| Command | `SendSMSV1` | `SendEmailV1` | `SEND_PUSH`, then event `MOBILE_NOTIFICATION_INITIATED` | `SEND_WHATSAPP` |
| Core function | `SendSMS` | `Handle` in sendmail | `SendPush`, then `Handle` in the notifications consumer | `SendWhatsApp` |
| Provider | Twilio. The older Horus path uses Twilio Notify through `notifier-pusher` (18 Dec) | SendGrid | FCM, APNs | GymSales, which sends through Twilio (18 Dec) |
| Tenant setup | Sub-account and messaging services per location | Shared sub-user; own domain only for hardcoded corporate customers | Certificate per app; one Firebase project | Enabled in GymSales, with a WhatsApp number in a Twilio sub-account (18 Dec) |
| Usage control | Prepaid credits | None | None | Monthly allowance, optional unlimited overage |
| Outbound record | Every attempt | Four staff source types only | Log per send per platform | None |
| Delivery status | Raw callbacks stored | Campaign mail only | Per-device provider feedback | None |
| Inbound | Stored; keywords change consent | Mail-to unsubscribe only | — | Keywords change consent; content not stored |
| Biggest caveat | Duplicate send and double debit on certain failures | API says OK even if queuing failed | Provider failures never retried | The session rule, message storage, a consent notice and delivery status all live in GymSales, and GymSales ignores the idempotency key (18 Dec) |
| Queue alarm (18 Dec) | Yes | Yes for the standard and priority queues; none for the to-address and new-member queues | Yes | None |
| Which code serves staff sends in production (18 Dec) | `communications`; Horus routes are also published | `communications` | The Core API for group messages | `communications` |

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
| Dead-letter queue (18 Dec) | Where a command goes after its second failed receive. Named `glofox-<queue>-deadletter-<env>` |
| Route table (18 Dec) | The list, in `gf-routing-infra`, that maps each URL pattern to the service that answers it |
| `notifier-pusher` (18 Dec) | A service that turns internal events into calls to outside systems. It sends the SMS of the older Horus path |
| Triage (18 Dec) | The first step of `notifier-pusher`: it reads every event and re-publishes it with a label that says which runtime should handle it |
| Twilio Notify (18 Dec) | A Twilio product, different from the messaging services `communications` uses. The older SMS path sends through it |
| Audience (18 Dec) | A saved set of filters that defines who a campaign is for |
| `member-aggregate` (18 Dec) | The service that turns an audience into a list of members, from a copy of member data |
| Priority queue (18 Dec) | A second email queue for commands that carry a high-priority attribute. Only sign-in and verification codes use it |
| Integrator (18 Dec) | A partner system registered to receive events for the locations of a namespace |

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
| 13 | Two receives, then a dead-letter queue, as the default for every queue (18 Dec) | `gf-app-infra/modules/sqs/variables.tf:L47-L63` | Poison commands leave quickly; a short outage also parks good commands |
| 14 | A fast lane for email, chosen by a message attribute (18 Dec) | `gf-app-infra/modules.tf:L2274-L2284` | Sign-in codes are not delayed by campaigns; other urgent mail is not in the lane |
| 15 | Gateways route by path and leave authentication to each service (18 Dec) | `gf-routing-infra/modules/http-apigw-authorizer/lambda/origin-authorizer/index.js:L1-L68` | Traffic can move between implementations without client changes; every route is only as protected as its service makes it |
| 16 | Outbound integrations in one event-driven service with one runtime per integration (18 Dec) | `glofox/packages/notifier-pusher/src/services.ts:L43-L111` | Partners are isolated from each other; member data leaves through one place that logs much of it |
| 17 | Campaign audiences computed from a copy of member data (18 Dec) | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L1414-L1445` | Heavy queries stay off the Core database; the copy's age is unknown |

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

### Third hour: around the edge (added 18 December 2026)

16. `gf-app-infra/modules.tf:L2235-L2372`: every `communications` queue, its topic and its filter. Read it next to `gf-app-infra/modules/sqs/main.tf:L4-L28`, which is how each queue is built.
17. `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L249-L282`: a slice of the production route table. Search this file whenever you need to know which service answers a path.
18. `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L28-L89`: the sender of the older SMS path, in sixty lines.
19. `users/cmd/users/internal/notifications/service.go:L38-L54`: what `users` publishes after a registration.
20. `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48`: the one publisher on the priority queue.
21. `member-aggregate/cmd/member-aggregate/usecase/users_finder.go:L45-L75`: an audience becoming a query.
22. `gymsales/app/workers/external_whatsapp_sender_worker.rb:L37-L113`: what happens to a WhatsApp message after Glofox hands it over. This path is relative to the separate `gymsales` clone.
23. Added in the second pass of 18 December: `api/app/Glofox/Domain/Transactional/Events/Listeners/SendBookingConfirmation.php:L49-L58` for the online class link, and `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L258-L409` for agreements. They are walked through in [32](32-video-deep-dive.md) and [33](33-forms-deep-dive.md).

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
| A command failed and then disappeared (18 Dec) | The dead-letter queue of that channel | Second failed receive. WhatsApp, email-to-address and new-member dead-letter queues have no alarm |
| SMS sent from an older screen or through Horus not received (18 Dec) | Logs of the Twilio runtime of `notifier-pusher`; then the Horus message report | Provider error reported to Horus and refunded; no retry on this path |
| Sign-in code email late or missing (18 Dec) | The priority email queue and its alarm | Priority consumer switched off; the attribute missing, so the command went to the normal queue |
| Welcome email missing (18 Dec) | Was `NEW_MEMBER_ADDED` published? Then the new-member dead-letter queue | A failed publish in `users` is only logged; the queue has no alarm |
| WhatsApp accepted by Glofox but not delivered (18 Dec) | The message's status in GymSales | No number or sub-account, provider rejection, failed consent notice. Glofox is not told |
| Member missing from a campaign (18 Dec) | Is the member in the audience data yet? | The audience comes from a copy of member data whose delay is unknown |
| Email consent changed and nobody did it (18 Dec) | Consent source on the member | A subscribe or unsubscribe at the mailing-list provider |

---

## 10. Frequently asked questions

**Does Glofox have chat, voice or video? (added in the second pass of 18 December)**
Not as channels. Staff can hold a two-way thread with a member, but every message in it is an SMS or a WhatsApp message. Staff can log a phone call, and an automation can create a "Call" task, but nothing dials. An online class sends the member a join link by email; what the link opens is a service whose code was not provided. See [30](30-chat-deep-dive.md), [31](31-voice-deep-dive.md) and [32](32-video-deep-dive.md).

**What does a member receive when asked to sign a document? (added in the second pass of 18 December)**
An email from Glofox with a link, and a second one after signing. The signing itself happens at a document provider, which is told not to send email of its own. `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php:L90-L119`, `gopkg/cmd/electronic-agreements/drivers/document/pandadoc/document.go:L287-L292`

**Can an automation do something other than send a message? (added in the second pass of 18 December)**
Yes: it can create a task for staff. The task goes to a task-management service that was not analysed. `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/task/TaskActionExecutor.java:L75-L100`

**Is there one service that sends everything?**
Mostly. `communications` sends SMS, email and WhatsApp and decides push eligibility. `push-notifications` talks to Apple and Google. Older paths in Horus and the Core API also exist.

**Does a 200 from a send endpoint mean the message was sent?**
No. It means commands were queued. For email it does not even guarantee that; a publish failure is logged and the response is still 200. `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L79-L88`

**Can a message be delivered twice?**
Yes. `communications` has no deduplication, so a queue redelivery can repeat a send. `automations` does check, before it asks for a send, that the same trigger or campaign message has not already reached the recipient. See [12](12-reliability-and-error-handling.md) and [23](23-automations-send-decisions.md).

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
No rate limiting of messages was found by searching the first five repositories, and none in the services added on 18 December. Those services do have two request limits (ten password-reset requests per member in 24 hours, and a limit on second sign-in factor attempts), and the public gateway has one default throttle for all callers. Quiet hours exist in one place: an event-driven automation whose trigger asks for it is held outside 09:00 to 20:00 location time and sent the next morning. Staff sends, campaigns and scheduled triggers have none. A workflow trigger that matches more recipients than a fixed limit is cancelled. See [23](23-automations-send-decisions.md).

**How do I add a new merge tag?**
For automation email, in the `automations` token enum and its resolver. `communications` has a separate, smaller list. See [20](20-communication-templates-deep-dive.md).

**How do I test a webhook locally?**
Twilio signature checks are skipped outside the production environment name. For GymSales there is a signing tool. `communications/cmd/communications/commands/gymsales-webhook-signer/README.md:L1-L10`

**What happens to a command that always fails?**
It returns to the queue once, about two minutes later. After the second failed receive the queue moves it to a dead-letter queue, where it stays for 14 days. The queue definitions were read on 18 December. `gf-app-infra/modules/sqs/main.tf:L4-L28`

**Is the old SMS path still in use? (18 Dec)**
It is deployed and routed: Horus accepts the request, `notifier-pusher` sends it through Twilio Notify, and two sender containers are configured in production. Whether anyone still calls it is a traffic question that code cannot answer. Twilio has announced an end date for Notify; see [26](26-notifier-pusher-and-horus-sms.md), section D.3.

**Which code answers a path in production? (18 Dec)**
Whatever the route table says. For `/2.0/messages` (transactional templates), member consent, registration and staff group push it is the Core API, although newer implementations exist. For announcements it is `communications`. See [25](25-gateway-routing-and-exposure.md), section D.

**Who sends the sign-in code email? (18 Dec)**
`auth-v2` builds it and publishes it with a priority attribute; `communications` sends it through SendGrid from a separate queue. It does not use the template system. See [27](27-users-auth-and-audience-services.md), section C.

**Who decides who receives a campaign? (18 Dec)**
`member-aggregate`. It applies the audience's saved filters to a copy of member data and returns active members of the location. It does not filter on consent; `automations` and `communications` do that afterwards.

**Does WhatsApp go to Meta?**
Not from Glofox code. It goes to GymSales. The GymSales code, read on 18 December, sends it through Twilio's WhatsApp interface from a sub-account that belongs to the location's WhatsApp number. What Twilio does next is provider behaviour. See [28](28-gymsales-side-of-whatsapp.md).

**Which team owns this?**
`CODEOWNERS` assigns `communications`, `automations` and the communication parts of `api` to `@glofoxinc/connect`. `communications/CODEOWNERS:L1-L2`. In the added repositories it names `@glofoxinc/users` for `users` and `auth-v2`, `@glofoxinc/crm-ops` for `member-aggregate`, `@glofoxinc/platform` for `notifier-pusher` and `@glofoxinc/SRE` for the routing gateways (18 Dec). These are GitHub team handles, not a statement of who does the work day to day.

**Is the platform compliant with regulation X?**
This analysis cannot say. It lists the controls that exist and the ones that were not found. See [14](14-security-and-compliance.md).

---

## 11. A 30-minute walkthrough agenda

Audience: engineers from another team. Goal: they can draw the architecture afterwards and know where the risks are.

| Time | Topic | Show | Say |
|---|---|---|---|
| 0:00–0:03 | Why we are here | Capability table from [00](00-executive-summary.md) | Four channels, consent and templates. Thirteen Glofox repositories and one path of another product. What is and is not in scope |
| 0:03–0:08 | The one pattern | Overall diagram, [16](16-architecture-diagrams.md) section 1 | Initiator, command, queue, consumer, provider, webhook. IDs not contact details. Asynchronous |
| 0:08–0:13 | One send end to end | SMS sequence diagram, [03](03-sms-deep-dive.md) section D | The nine steps. Credits. Where it can skip silently. Where it can duplicate |
| 0:13–0:17 | How the other channels differ | Table in section 4 of this guide | Email sub-users and events; push split across two services; WhatsApp through GymSales and then Twilio; a second SMS path through `notifier-pusher` |
| 0:17–0:22 | Consent | Consent diagram, [16](16-architecture-diagrams.md) section 4 | One write endpoint, two stores, four different read rules. Schemas by country |
| 0:22–0:25 | Tenancy and providers | Channel-to-provider diagram, [16](16-architecture-diagrams.md) section 3 | Sub-account per location for SMS; shared sub-user for email; customer exceptions in code |
| 0:25–0:28 | Reliability and risk | Loss and duplication diagram, [12](12-reliability-and-error-handling.md) section 5 | At-least-once, no dedupe in `communications`, silent skips. Two attempts, then a dead-letter queue that nothing replays; three queues without alarms. Personal data in logs |
| 0:28–0:30 | What we do not know | Summary table in [17](17-unknowns-and-gaps.md) | The traffic split between the two SMS paths, volumes, the data pipeline behind audiences, retention and erasure, runtime configuration. Next steps |

If you only have ten minutes: rows 2, 5 and 8.

Likely questions and where the answers are: "what about retries?" → [12](12-reliability-and-error-handling.md) section 2; "where is X stored?" → [11](11-data-storage-and-models.md) section 2; "who calls whom?" → [15](15-cross-repository-dependencies.md) sections 5 and 6.

---

## 12. Presenter's cheat sheet

**Numbers that come from code.**

| Fact | Value | Evidence |
|---|---|---|
| Repositories analysed | 13 Glofox repositories, plus the WhatsApp path of GymSales (18 Dec) | [01](01-repository-inventory.md) |
| Deployable binaries in `communications` | 3 | [01](01-repository-inventory.md) |
| Queues consumed by `communications` | 8 | [15](15-cross-repository-dependencies.md) section 4 |
| Messages per receive, visibility timeout | 10, 120 seconds | `communications/cmd/communications/internal/queue/consumer.go:L13-L16` |
| Receives before a command is dead-lettered; days it stays there (18 Dec) | 2; 14 | `gf-app-infra/modules/sqs/variables.tf:L47-L63`, `gf-app-infra/modules/sqs/main.tf:L4-L14` |
| `communications` queues with an alarm, out of nine (18 Dec) | 6 | [24](24-messaging-infrastructure-and-alerting.md), section H |
| Route patterns in the production route table (18 Dec) | 329 | [25](25-gateway-routing-and-exposure.md) |
| Event names on the `notifier-pusher` queue (18 Dec) | 58 | `gf-app-infra/modules.tf:L641-L654` |
| Password-reset requests allowed per member in 24 hours (18 Dec) | 10 | `users/cmd/users/internal/passwordreset/internal/ratelimit/limiter.go:L12-L15` |
| Hours of the WhatsApp session rule, enforced in GymSales (18 Dec) | 24 | `gymsales/app/models/external_whatsapp.rb:L83-L86` |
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
- "Glofox sends WhatsApp to Meta" or "to Twilio". It sends to GymSales. What can be said since 18 December: GymSales sends through Twilio.
- "A failed message is retried until it works." It is retried once.
- "The new service handles that path", without checking the route table first.
- "The old SMS path is dead." It is deployed and routed; its traffic is unknown.

**Do say.**

- "This is what the code at these commits does." Commits are pinned in the [README](README.md).
- "This part could not be verified", with the section of [17](17-unknowns-and-gaps.md).
