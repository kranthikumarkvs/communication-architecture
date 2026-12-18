# 21 — IPS template pre-fill for Glofox

A code-derived first draft of the IPS Communication Domain requirements template (v0.1) for Glofox. It follows the template's own structure: Part A once, Part B once per feature with the Part C questions answered inside.

*Corrected on 17 December 2026: the rows on quiet hours, scheduling and localisation changed. The changes are listed under Corrections in the [README](README.md).*

*Extended on 18 December 2026, after eight more Glofox repositories and the WhatsApp path of GymSales were read. Answers that changed carry the mark "(18 Dec)". The largest changes: SMS has two send paths; the WhatsApp provider behind GymSales is Twilio; retries, dead-letter queues and alarms are now known; and several "not provided" dependencies are described from their own code.*

**How to use it.** Treat every answer as a draft for the Glofox team to confirm or correct. Three kinds of answer appear:

| Marker | Meaning |
|---|---|
| *(code)* | Read from source at the pinned commits. Follow the linked deep dive for references |
| *(context)* | From the meeting transcript of 16 December 2026. Not verified in code |
| **Team input needed** | Cannot come from source: volumes, opinions, wishes, contacts |

Sections 15 and 16 of the template ask for the team's wishes and pain points. Those are theirs to write. To save time, each has a short list of "observations from code" that the team may want to adopt, rewrite or reject. They are the analyst's observations, not the team's position.

---

## Part A. Product profile

| Field | Answer |
|---|---|
| Product and team, contact person | Product: Glofox. Code ownership: GitHub team `@glofoxinc/connect` owns the `communications` and `automations` repositories and the communication, notification and consent paths of the Core API *(code: `communications/CODEOWNERS:L1-L2`, `automations/.github/CODEOWNERS:L1`, `api/CODEOWNERS:L79`)*. Added 18 Dec: `@glofoxinc/users` owns `users` and `auth-v2`, `@glofoxinc/crm-ops` owns `member-aggregate`, `@glofoxinc/platform` owns `notifier-pusher`, `@glofoxinc/SRE` owns the routing gateways *(code: `users/CODEOWNERS:L1-L2`, `auth-v2/CODEOWNERS:L1-L2`, `member-aggregate/CODEOWNERS:L1-L2`, `glofox/.github/CODEOWNERS:L7`, `gf-routing-infra/CODEOWNERS:L1-L2`)*. Contact person: **Team input needed** |
| Tenancy model and number of tenants | Namespace (brand or white-label app) → corporate group → location (also called branch or studio) → member. Almost all communication settings are per location *(code; [10](10-tenant-configuration.md))*. Number of tenants: **Team input needed** |
| Regions and countries served | Not derivable from code. Country-specific logic exists for the United States, Canada, United Kingdom, Australia, New Zealand, Poland, the Netherlands and France (SMS registration and consent schemas). Deployment variable files show a single cloud region *(code)*. Full list: **Team input needed** |
| Communication code location and repos | Services, not only the monolith. `communications` (Go; three binaries: API and consumers, `push-notifications`, `communications-reports`), `automations` (Java; orchestration), `api` (PHP monolith; consent endpoint, transactional email, legacy routes), `horus` (TypeScript; older SMS API and reports), `gopkg` `desk` (Go; internal SMS set-up tool). Added 18 Dec: `users` and `auth-v2` (Go; password reset, sign-in codes, device storage), `notifier-pusher` in the `glofox` monorepo (TypeScript; the older SMS path, partner webhooks, a mailing-list link), `member-aggregate` with `audiences` (Go; campaign recipients), four infrastructure and gateway repositories (Terraform), and the WhatsApp path of GymSales (Ruby; another product). Still not provided: front ends, the flag service, `php-parity`, `bulk-updates` *(code; [01](01-repository-inventory.md))* |
| Languages, frameworks, cloud, queues and databases | Go with gorilla/mux and an in-house service kit; Java 17 with Spring Boot 3; PHP 7.4 with CakePHP 2.10; TypeScript with Fastify. AWS: SNS topics, SQS queues, S3, container services. MongoDB (four logical databases) and one MySQL schema for email reporting. Added 18 Dec: Terraform for infrastructure; Redis in `users` and `notifier-pusher`; a copy of member data queried through an analytics query engine for audiences; two gateway layers in front of every service *(code; [01](01-repository-inventory.md), [11](11-data-storage-and-models.md), [25](25-gateway-routing-and-exposure.md))* |
| Teams that own communications and how responsibilities are split | Only the `CODEOWNERS` evidence above. Split between engineering, support and onboarding: **Team input needed** |
| Providers and accounts per channel | SMS: Twilio, one sub-account per location under a parent account; one corporate group shares an account and short codes. Email: SendGrid, sub-users for test, system, shared customer and three corporate groups. Push: Apple APNs (certificate per app) and Firebase Cloud Messaging (one project). WhatsApp: through the GymSales product's API; GymSales sends through Twilio, with one Twilio sub-account per WhatsApp number (18 Dec). SMS on the older Horus path: Twilio Notify, sent by `notifier-pusher` (18 Dec). A mailing-list provider (Mailchimp) is linked for list sync and consent, not for sending (18 Dec) *(code; [09](09-provider-integrations.md))* |
| Architecture docs, ADRs, Miro and Confluence links | This documentation package. `gopkg/adr` holds ten decision records, none about communications *(code)*. `notifier-pusher` has decision records of its own about its purpose and its triage design (18 Dec) *(code; [26](26-notifier-pusher-and-horus-sms.md))*. A central decision-record repository, Confluence pages and Miro boards were mentioned as existing and possibly out of date *(context)*. Links: **Team input needed** |

---

## Part B. Feature: SMS

| Section | Draft answer |
|---|---|
| 1. Feature and owner | SMS. `@glofoxinc/connect` *(code)*. Status: implemented and configured for the production-like environment; a second, older implementation exists in Horus. It is complete, deployed and routed in production: Horus publishes an event and `notifier-pusher` sends the message through Twilio Notify (18 Dec; [26](26-notifier-pusher-and-horus-sms.md)). Which one carries traffic: **Team input needed** ([17 §2](17-unknowns-and-gaps.md)) |
| 2. How it works today | 1. Staff send from the dashboard, or an automation action fires. 2. One `SendSMSV1` command per recipient is published to SNS. 3. A consumer in `communications` checks location, sender configuration, consent, phone number and credits. 4. Credits are debited and Twilio is called through the location's messaging service. 5. The attempt is stored; an interaction is written on the member. 6. Twilio's status callback is stored as a raw report. 7. Replies arrive on an inbound webhook, are stored, and keywords update consent. 8. Reports and conversation views read these records *(code; [03](03-sms-deep-dive.md))* |
| 3. Functionality delivered | Send: yes. Schedule: only through automations. Retry: one queue redelivery after about two minutes, then the command moves to a dead-letter queue (18 Dec; [24](24-messaging-infrastructure-and-alerting.md)); no provider-level retry. The older Horus path does not retry a provider error at all (18 Dec). Throttle: not found in the services; the public gateway has one default throttle for all callers (18 Dec). Receive replies: yes. Delivery status: raw provider callbacks stored. Opt-out: reply keywords, opt-out wording appended. Two-way: yes, conversation views with unread counts. Attachments (MMS): not found. Localisation: not found *(code)* |
| 4. Who uses it | Location staff (dashboard, pro app); automations; support and onboarding through Desk for set-up, balance and registration. Integrator or public API for SMS: not found *(code)* |
| 5. Tech stack | Go service `communications`; `twilio-go` SDK; SNS and SQS; MongoDB. APIs: `POST /communications/v1/sms/send`, conversation routes, internal configuration routes. Command: `SendSMSV1`. Webhooks: status, inbound, short-code inbound, registration events. Older path (18 Dec): Horus (TypeScript), the event `SMS_TRIGGERED`, `notifier-pusher` (TypeScript) with the Twilio Node client and Twilio Notify *(code)* |
| 6. Configuration | Per location: SMS feature switch, Twilio sub-account and messaging services, sender type, registration bundles, credit balance, opt-out wording. Set by support in Desk, which calls `communications`; Twilio resources are created by code. Country rules and consent schemas are data or code *(code; [10](10-tenant-configuration.md))* |
| 7. Multi-tenancy and region rules | One Twilio sub-account per location. Sender set-up is "split" (separate marketing and transactional services) or "mixed" (one service; United States and Canada, two corporate groups only). Toll-free numbers and verification for the United States and Canada; regulatory bundles for the United Kingdom and Australia; alpha sender registration; shared short codes for one corporate group in New Zealand *(code)* |
| 8. Pros | Observations from code: per-location provider isolation; atomic credit debit with a ledger; consent resolved centrally with regional schemas; registration status fed back by callbacks and Slack; clear command contract. Team view: **Team input needed** |
| 9. Cons and challenges | Observations from code: a retry after a late failure can send twice and debit twice; permanent provider errors are retried like temporary ones; consent skips leave no record; two Twilio client stacks and an older send path remain; customer exceptions are hardcoded; metrics are gathered by script. Added 18 Dec: two send implementations with different retry, refund and consent behaviour; the older one depends on Twilio Notify, for which Twilio has announced an end date (external source, cited in [26](26-notifier-pusher-and-horus-sms.md), section D.3); an internal route hands a location's Twilio credentials to any holder of a shared API key. Registration rules change by region and were hard to mirror in tooling *(context)*. Team view: **Team input needed** |
| 10. Data and storage | Every attempt with recipient phone and message body; raw status callbacks; inbound messages with sender phone and text; credit ledger; sender configuration including the sub-account token. No retention rule found. Added 18 Dec: on the older path the phone numbers and text travel inside an event that `notifier-pusher` re-publishes and writes to its log; commands wait in queues for up to a day and in dead-letter queues for 14 days *(code; [11](11-data-storage-and-models.md))* |
| 11. Consent and compliance | Checked in `communications` before every send through the consent resolver (marketing always; transactional depending on schema and sender type), and before that by automations. Opt-out by keyword; opt-out wording appended. Quiet hours: only for event-driven automations, which can be held outside 09:00 to 20:00 location time; none for staff sends or campaigns *(code; [23](23-automations-send-decisions.md))* |
| 12. Monthly volume and peak load | **Team input needed.** Not in code. Scripts exist that pull SMS metrics from the tracing platform into a spreadsheet |
| 13. Billing and limits | Prepaid SMS credits per location: bundles, top-ups, optional monthly credit subscription; one credit per message segment; refund when the provider rejects *(code)*. Billing and invoicing around credits are described as legacy and manual *(context)* |
| 14. Observability | Structured logs with request and location IDs, traces, Slack alerts for provisioning and registration, Desk screens, Horus SMS reports. No alert rules in the service code. Alarm definitions live in a separate repository (18 Dec): queue-age and dead-letter alarms for the SMS queue in production and a queue alarm for the Twilio runtime of `notifier-pusher`; none was found for the Horus service *(code; [13](13-observability-and-operations.md), [24](24-messaging-infrastructure-and-alerting.md))* |
| 15. Wishes for the shared platform | **Team input needed.** Observations from code: idempotent sends; an outcome record for skipped messages; permanent-versus-temporary error handling; sender registration as a managed capability; tenant exceptions as data |
| 16. Pain points and how you would design it | **Team input needed.** *(context)*: regional registration complexity was moved out of the internal tool and onto the provider console with callbacks |
| 17. Dependencies and open questions | Depends on the Core API (members, locations, dictionary, interactions, consent endpoint), Desk, Horus, the flag service, and for the older path `notifier-pusher` (18 Dec). Open: [17 §2](17-unknowns-and-gaps.md) (traffic split) and §9. §1 and §3 were closed on 18 December |

**Part C, SMS.** Sender type per region: toll-free in the United States and Canada (split), A2P long code for two corporate groups (mixed), short codes for one group in New Zealand, bundles and numbers or alpha senders elsewhere according to a per-country table. One-way or two-way: per-country configuration flag. Registration flow and who runs it: started from Desk, executed by `communications` against Twilio, with status callbacks; some steps are done by support in the provider console *(context)*. Account per location: yes. Delivery receipts and inbound: both handled; see rows 2 and 3. Added 18 Dec: a second provider product, Twilio Notify, is used on the older path.

---

## Part B. Feature: Email

| Section | Draft answer |
|---|---|
| 1. Feature and owner | Email. `@glofoxinc/connect` *(code)*. Status: implemented and configured for the production-like environment |
| 2. How it works today | 1. Staff send or preview from the dashboard; automations run email actions; the Core API and the `users` service request transactional mail; `auth-v2` requests sign-in and verification code emails (18 Dec). 2. A `SendEmailV1` (or to-address, or from-template) command is published. 3. A consumer looks up the recipient, applies the blocked-domain list and the consent rule, chooses sender and SendGrid sub-user, adds unsubscribe headers for marketing, replaces tokens, loads attachments. 4. One HTTPS call to SendGrid per recipient. 5. Staff-sent mail is stored; an interaction is written. 6. For campaign mail, SendGrid events are verified, republished, stored in MySQL and served as insights *(code; [04](04-email-deep-dive.md))* |
| 3. Functionality delivered | Send: yes. Schedule: through automations, and through five time-based transactional triggers in the Core API that were not traced. Retry: one queue redelivery after about two minutes, then a dead-letter queue (18 Dec); none in the provider client. Priority: a separate queue for sign-in and verification codes, used only by `auth-v2` (18 Dec). Throttle: not found. Receive replies: reply-to can point at the location's own address; no inbox in Glofox. Delivery status: campaign mail only. Opt-out: link, one-click header, mail-to. Two-way: no. Attachments: yes, through S3. Localisation: only for transactional email rendered by the Core API, in the location's language *(code)* |
| 4. Who uses it | Location staff; automations; other platform services for transactional mail. Integrators: not found *(code)* |
| 5. Tech stack | Go; plain HTTPS to SendGrid v3; SNS and SQS; MongoDB for staff-sent mail; MySQL for events; S3 for attachments; BeeFree editor. APIs: send, preview, insights, unsubscribe. Commands: `SendEmailV1`, `SEND_EMAIL_TO_ADDRESS`, `SEND_EMAIL_FROM_TEMPLATE` *(code)* |
| 6. Configuration | From-name and reply-to from the location profile. Sending domain and sub-user: source code. Blocked domains and unsubscribe settings: environment variables. Template overrides: per location in the database *(code)* |
| 7. Multi-tenancy and region rules | Shared SendGrid sub-user and shared sending address for most locations; three corporate groups have their own sub-user and domain in code. No regional rules found *(code)* |
| 8. Pros | Observations from code: three unsubscribe mechanisms including one-click; signed event webhooks; context data links events back to campaigns; non-production traffic is forced to a test sub-user. Team view: **Team input needed** |
| 9. Cons and challenges | Observations from code: the send API answers OK even when queuing failed; delivery events only for campaign mail; no bounce or complaint suppression logic; custom domains need a code change; message history only for four staff sources; the monolith can bypass everything through an SMTP fallback. Added 18 Dec: password-reset and welcome mail share the normal queue with campaigns; sign-in code emails are English only and outside the template system; the email-to-address and new-member queues have no alarm. A wish to move to one SendGrid account per location, and customer demand for custom domains, were mentioned *(context)*. Team view: **Team input needed** |
| 10. Data and storage | Staff-sent subject and HTML body; delivery and engagement events with recipient personal data stored decrypted; nothing for other mail. No retention rule found for these records. Added 18 Dec: attachments expire from their bucket after seven days; the reporting database is encrypted at rest and keeps seven days of backups in production *(code; [24](24-messaging-infrastructure-and-alerting.md), section G)* |
| 11. Consent and compliance | Marketing mail: member's email consent flag, else the older marketing flag. Transactional and system mail: not checked. Unsubscribe headers on marketing mail only. Quiet hours: only for event-driven automations, which can be held outside 09:00 to 20:00 location time; none for staff sends or campaigns *(code; [23](23-automations-send-decisions.md))* |
| 12. Monthly volume and peak load | **Team input needed** |
| 13. Billing and limits | None found in code |
| 14. Observability | Logs, traces, email insights API for campaign mail. SendGrid message ID is not captured. Added 18 Dec: queue-age and dead-letter alarms exist for the standard and priority email queues in production *(code; [24](24-messaging-infrastructure-and-alerting.md), section H)* |
| 15. Wishes for the shared platform | **Team input needed.** Observations from code: per-tenant sending domains as configuration; delivery status for all mail; suppression handling; synchronous error on failed acceptance |
| 16. Pain points and how you would design it | **Team input needed.** *(context)*: custom domains; an email inbox feature that exists in another product; where sent messages should be stored |
| 17. Dependencies and open questions | Core API (members, staff, locations, consent endpoint, interactions), automations (context data, encryption keys), `users` and `auth-v2` as publishers (18 Dec). Open: [17 §13](17-unknowns-and-gaps.md). §4 and §6 were closed on 18 December |

**Part C, Email.** Provider and account structure: SendGrid with sub-users as above. Custom domain set-up: manual and in code. Marketing and transactional separation: by a flag on the command, not by account. Bounce, spam and unsubscribe: bounce and spam stored for campaign mail, not acted on; unsubscribe fully handled. Inbound inbox: not found; only mail-to unsubscribe is parsed.

---

## Part B. Feature: Push notifications

| Section | Draft answer |
|---|---|
| 1. Feature and owner | Push notifications. `@glofoxinc/connect` *(code)*. Status: implemented and configured for the production-like environment |
| 2. How it works today | 1. An automation publishes `SEND_PUSH`, or staff use the group-message endpoint (served by the Core API in production, 18 Dec), or another service emits the push event. 2. `communications` checks the member, device and consent and emits `MOBILE_NOTIFICATION_INITIATED`. 3. `push-notifications` splits tokens by platform, picks the app certificate and calls FCM or APNs. 4. A log document with provider feedback is stored; a 14-day in-app feed record is kept *(code; [05](05-push-notifications-deep-dive.md))* |
| 3. Functionality delivered | Send: yes. Schedule: only through automations. Retry: none for provider failures. Throttle: not found. Receive replies: not applicable. Delivery status: provider feedback per device at send time. Opt-out: consent flags. Attachments, images, deep links: not found. Localisation: not found *(code)* |
| 4. Who uses it | Location staff; automations; member apps (device registration and feed) *(code)* |
| 5. Tech stack | Go; Firebase Admin SDK; `apns2` library with certificates from S3; SNS and SQS; MongoDB. APIs: device registration, member feed, delivery log, legacy group-message and send-to-devices routes *(code)* |
| 6. Configuration | App bundles per namespace; APNs certificate per app uploaded through Desk; one Firebase project; a location flag for Android *(code)* |
| 7. Multi-tenancy and region rules | White-label apps are separated by bundle and namespace. Two customer namespaces are excluded by a flag because that customer has its own app. No regional rules *(code)* |
| 8. Pros | Observations from code: delivery separated from eligibility; per-device feedback stored; certificate lookups cached. Team view: **Team input needed** |
| 9. Cons and challenges | Observations from code: one device per member; platform guessed from token length; dead tokens never cleaned up; no retry; full events including tokens written to logs; a delivery-log route without authentication middleware (not published on either gateway, 18 Dec); expiring certificates detected only on failure. Added 18 Dec: the device is written by another service through a queue whose dead-letter queue has no alarm; the push event is also passed to partner webhooks. Team view: **Team input needed** |
| 10. Data and storage | Delivery log with message text and device tokens; feed record for 14 days; device on the member record *(code)* |
| 11. Consent and compliance | Marketing push needs either the older marketing flag or push consent. Transactional push is not checked. Staff can override with a flag on the group-message request *(code)* |
| 12. Monthly volume and peak load | **Team input needed** |
| 13. Billing and limits | None found in code |
| 14. Observability | Logs, traces with certificate and topic attributes, delivery-log route. Added 18 Dec: service and queue alarms exist for `push-notifications` in production *(code; [24](24-messaging-infrastructure-and-alerting.md), section H)* |
| 15. Wishes for the shared platform | **Team input needed.** Observations from code: token lifecycle management; multiple devices per member; retry for temporary provider errors; rich content |
| 16. Pain points and how you would design it | **Team input needed** |
| 17. Dependencies and open questions | `users` service (device writes), Core API (also the group-message implementation in production), Desk (certificates). `notifier-pusher` only forwards the push event to partners (18 Dec). Open: [17 §7](17-unknowns-and-gaps.md), narrowed. §1 and §4 were closed on 18 December |

**Part C, Push.** Providers: APNs and FCM. Token registration and device lifecycle: registered by the member app; written by the standard consumer of the `users` service, newest registration wins (18 Dec); one per member; no expiry or clean-up found. Topics or segments: not found. Rich content and deep links: not found. Legacy endpoints left: yes, in both `push-notifications` and the Core API; production group messages are routed to the Core API (18 Dec).

---

## Part B. Feature: WhatsApp

| Section | Draft answer |
|---|---|
| 1. Feature and owner | WhatsApp. `@glofoxinc/connect` for the Glofox side *(code)*. Status: implemented behind a feature flag and GymSales enablement; described as built for a specific enterprise customer by reusing another product's integration *(context)* |
| 2. How it works today | 1. Staff send free text or a template; automations send a template. 2. `SEND_WHATSAPP` command. 3. `communications` checks the location's schema, the member, consent and the monthly allowance. 4. It calls the GymSales API. GymSales rejects free text outside a 24-hour window, sends a consent notice of its own before a first message, and sends through Twilio (18 Dec; [28](28-gymsales-side-of-whatsapp.md)). 5. Usage is counted; an interaction is written. 6. Conversations are read live from GymSales. 7. Inbound keywords update consent *(code; [06](06-whatsapp-deep-dive.md))* |
| 3. Functionality delivered | Send: yes. Schedule: only through automations. Retry: up to three client retries on a 5xx from GymSales, and one queue redelivery (18 Dec). Throttle: monthly allowance. Receive replies: shown from GymSales; not stored in Glofox. Delivery status: not available in Glofox; GymSales records it (18 Dec). Opt-out: keywords. Two-way: yes. Attachments or media: not found. Localisation: not found *(code)* |
| 4. Who uses it | Location staff; automations *(code)*. Adoption: **Team input needed** |
| 5. Tech stack | Go; HTTPS to GymSales; SNS and SQS; MongoDB for allowance and usage only. APIs: send, status, usage, overage, conversations, templates; HMAC-signed inbound webhook *(code)* |
| 6. Configuration | Enablement in GymSales; WhatsApp channel in the consent schema; allowance by location, corporation or default (no writer found in code); overage mode through an API *(code)* |
| 7. Multi-tenancy and region rules | Per location, identified to GymSales by location ID. Number onboarding is in GymSales: a WhatsApp number bought in a Twilio sub-account, a switch on the company, and a link to the location ID (18 Dec) *(code)* |
| 8. Pros | Observations from code: atomic monthly counter; clear soft-skip rules; signed inbound webhook. Team view: **Team input needed** |
| 9. Cons and challenges | Observations from code: no delivery status; no stored history; provider rejections are silent; the session window is enforced by GymSales and a rejection is silent in Glofox (18 Dec); three template variables; duplicate risk on retry, and GymSales does not read the idempotency key (18 Dec); a failure after GymSales accepted the message is not reported back (18 Dec); the WhatsApp queue has no alarm (18 Dec). Customers were described as disappointed by provider constraints, and the bridged product as due for retirement *(context)*. Team view: **Team input needed** |
| 10. Data and storage | Glofox stores usage counters, allowance and overage settings only. Message content lives in GymSales, with the text; no clean-up job was found there (18 Dec) *(code; [28](28-gymsales-side-of-whatsapp.md), section G)* |
| 11. Consent and compliance | Consent resolver for marketing and transactional purposes; location schema must include WhatsApp. GymSales adds a consent notice before the first message to a recipient, which Glofox neither requests nor records (18 Dec). Quiet hours: only for event-driven automations, which can be held outside 09:00 to 20:00 location time; none for staff sends or campaigns *(code; [23](23-automations-send-decisions.md))* |
| 12. Monthly volume and peak load | **Team input needed.** Usage counters exist per location and month |
| 13. Billing and limits | Monthly included messages; overage `off` or `unlimited`; no pricing or billing code. A usage-limit design was described as recent work *(context)* |
| 14. Observability | Logs with skip reasons; usage API. No delivery reporting. No alarm for the WhatsApp queue or its dead-letter queue was found (18 Dec) *(code)* |
| 15. Wishes for the shared platform | **Team input needed.** Observations from code: direct provider integration with delivery status; template management; session-window handling; stored history |
| 16. Pain points and how you would design it | **Team input needed.** *(context)*: a direct integration, with or without Twilio in between, was being considered |
| 17. Dependencies and open questions | GymSales for everything provider-side, and through it Twilio (18 Dec); Core API; flag service. Open: [17 §5](17-unknowns-and-gaps.md) (narrowed on 18 December), §8 |

**Part C, WhatsApp.** Direct to Meta or through a provider: through GymSales, which sends through Twilio (18 Dec). Template approval flow: not in Glofox; in GymSales it is a manual flag plus the provider's content identifier (18 Dec). Session window rules: displayed by Glofox, enforced by GymSales for free text (18 Dec). Customer adoption and feedback: **Team input needed**. Credit or limit rules: monthly allowance and overage mode.

---

## Part B. Feature: Communication templates

| Section | Draft answer |
|---|---|
| 1. Feature and owner | Templates. `@glofoxinc/connect` for `communications` and `automations` *(code)*. Status: live as six separate mechanisms, not one feature |
| 2. How it works today | Transactional email: platform defaults with per-location overrides, rendered by `communications` or by the Core API. Automation email: visual designs stored by automations, rendered there. SMS and push: text typed into the automation action. Staff messages: written at send time. WhatsApp: templates held by GymSales. Sign-in and verification code emails: files inside `auth-v2`, outside all of the above (18 Dec) *(code; [20](20-communication-templates-deep-dive.md))* |
| 3. Functionality delivered | Create and delete automation email templates; override, enable and disable transactional templates; preview; merge tags. Versioning and cross-channel templates: not found. Approval: only a manual flag for WhatsApp templates in GymSales (18 Dec). Localisation: only in the Core API transactional renderer, by the location's language *(code)* |
| 4. Who uses it | Location staff; corporate groups for enterprise templates; platform for defaults *(code)* |
| 5. Tech stack | Core DB and automations DB in MongoDB; BeeFree editor; two token replacers (Java and Go) *(code)* |
| 6. Configuration | Per location in the dashboard; defaults as data *(code)* |
| 7. Multi-tenancy and region rules | Templates carry location, namespace and corporate ID; an enterprise flag marks shared ones. No regional variants *(code)* |
| 8. Pros | Observations from code: rich merge-tag list for automations; defaults with overrides for transactional mail. Team view: **Team input needed** |
| 9. Cons and challenges | Observations from code: six sources; two renderers with different token lists; the same routes implemented in two services, with production traffic going to the Core API one (18 Dec); no versioning or approval. Team view: **Team input needed** |
| 10. Data and storage | Template content in the databases above; no history *(code)* |
| 11. Consent and compliance | Consent wording is stored in consent schemas, not in templates. Optional moderation check on message text *(code)* |
| 12. Monthly volume and peak load | Not applicable to templates. Counts of templates: **Team input needed** |
| 13. Billing and limits | None found |
| 14. Observability | None specific |
| 15. Wishes for the shared platform | **Team input needed.** Observations from code: one template model across channels; one variable catalogue; versioning; localisation |
| 16. Pain points and how you would design it | **Team input needed** |
| 17. Dependencies and open questions | Automations (ownership of designs and merge tags), Core API (transactional rendering), GymSales. Open: which transactional emails are rendered by which service |

**Part C, Templates.** Who authors: location staff and the platform; not end customers. Variables and localisation: square-bracket tokens; localisation only in the Core API transactional renderer, by the location's language. Approval and versioning: not found. Per channel or shared: per channel. Where stored: see row 5. Link to automations and workflows: actions reference an email template, carry inline text, or carry a GymSales template ID.

---

## Part B. Feature: Consent management

| Section | Draft answer |
|---|---|
| 1. Feature and owner | Consent management. `@glofoxinc/connect` for both the `communications` service and the Core API consent code *(code: `api/CODEOWNERS:L140`)*. Status: live |
| 2. How it works today | 1. A member or staff user changes consent through one Core API endpoint; unsubscribe links and reply keywords call the same endpoint. Added 18 Dec: a mailing-list provider's webhook also sets email consent, and registration in the `users` service writes the first consent values. 2. The Core API asks `communications` to resolve purposes against the location's schema. 3. `communications` stores purposes and a history row for locations on a non-default schema. 4. The Core API stores one yes or no per channel on the member. 5. Senders check consent at send time, each in its own way *(code; [07](07-consent-management-deep-dive.md))* |
| 3. Functionality delivered | Per-channel and per-purpose consent; regional schemas with stored wording; history with IP, actor and source; bulk update when a location's schema changes; status API for other services *(code)* |
| 4. Who uses it | Members, staff, automations and Horus *(code)*. The shared contract also lists an external CRM integration service as a consumer of consent events; that service was not provided. Added 18 Dec: `notifier-pusher` consumes consent events and passes them to GymSales and to partners that subscribed; `member-aggregate` shows a copy of the marketing flags with audiences |
| 5. Tech stack | Go service with MongoDB; PHP endpoint in the monolith; commands and events over SNS and SQS *(code)* |
| 6. Configuration | Schema per location, chosen by country at creation and changeable through an internal API or scripts. Schema definitions are data *(code)* |
| 7. Multi-tenancy and region rules | Country to schema mapping in code: Poland, New Zealand (one corporate group), United States, Canada, the Netherlands and France have specific schemas; everything else uses a standard one *(code)* |
| 8. Pros | Observations from code: explicit model of channel and purpose; regional flexibility; audit history; fail-closed check in automations. Team view: **Team input needed** |
| 9. Cons and challenges | Observations from code: two stores to keep in step; four different send-time rules; a failed update still returns success to the client; requester rules differ by request format; no history for locations on the default schema; older flags still honoured. Added 18 Dec: a third, read-only copy for audience counts that treats "no record" as consent; a mailing-list link that can switch email consent on as well as off; registration that saves the member even when the consent sync fails. Team view: **Team input needed** |
| 10. Data and storage | Member flags in the Core DB; purposes, history and schemas in the Communications DB. A third copy of the marketing flags in the data behind audiences (18 Dec). No retention rule found *(code)* |
| 11. Consent and compliance | This feature is the control. See [07](07-consent-management-deep-dive.md) for how it is applied per channel and [14](14-security-and-compliance.md) for what was not found. No compliance conclusion is drawn |
| 12. Monthly volume and peak load | **Team input needed** |
| 13. Billing and limits | Not applicable |
| 14. Observability | Slack alerts for bulk jobs; logs; history collection *(code)* |
| 15. Wishes for the shared platform | **Team input needed.** Observations from code: one source of truth; one send-time check for all channels; history for every change |
| 16. Pain points and how you would design it | **Team input needed.** *(context)*: how to store and separate or encrypt data per tenant was raised as an open design question |
| 17. Dependencies and open questions | Core API and `communications` depend on each other for every consent write. Open: [17 §8](17-unknowns-and-gaps.md), §14 and, added 18 December, §20 (the data behind audiences) |

**Part C, Consent.** Consent model: channel by purpose, under a per-location schema chosen by country. Where stored and synced: two stores, synchronous call on write and commands for bulk changes. Transactional or marketing: both purposes modelled. Proof and audit: history with IP, actor, source and schema identifier for non-default schemas; consent wording kept in the schema. Integrator compatibility: an older request format is still accepted and consent events are published; integrator endpoints were not traced. Added 18 Dec: consent events reach GymSales and subscribed partners through `notifier-pusher`, and a mailing-list provider can write email consent. How consent is checked at send time: per channel, see [07](07-consent-management-deep-dive.md) section C.2.

---

## Outside the six features of the template

*Added in the second pass of 18 December 2026.* The template has six features: SMS, email, push notifications, WhatsApp, communication templates and consent management. Glofox was also checked for in-app, chat, voice, video and form-related communication. None of these is a seventh channel in the analysed code. Each either rides on one of the six features or sends nothing. The table says where each would show up if the team fills in the template. *(code)* throughout; detail in the deep dives [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md).

| Area | What Glofox has | Template feature it touches | Deep dive |
|---|---|---|---|
| In-app feed | A list of the notifications sent to a member, served by two implementations | Push notifications: a feed entry is written when a push is sent | [29](29-in-app-deep-dive.md), section B.1 |
| In-app announcements | News items the app asks for; nothing is sent | None. See [22](22-announcements-and-supporting-capabilities.md) | [29](29-in-app-deep-dive.md), section B.2 |
| Staff tasks | An automation can create a task for staff in place of a message | None: nothing reaches a member | [29](29-in-app-deep-dive.md), section B.4 |
| Chat | A staff conversation view built from SMS and WhatsApp messages. No live chat, widget or chatbot | SMS and WhatsApp | [30](30-chat-deep-dive.md) |
| Support tools | Staff and location records are copied to two vendors' tools for Glofox's own support of studios | None. A data-sharing fact, not a channel | [30](30-chat-deep-dive.md), section B.2 |
| Voice | Staff log calls; an automation can create a call task; nothing dials | Consent management only: "phone call" is a consent channel that nothing reads | [31](31-voice-deep-dive.md) |
| Video | An online class sends a join link in the booking confirmation | Email and communication templates | [32](32-video-deep-dive.md) |
| Electronic agreements | Signature request and signed confirmation, sent by Glofox; signing at a document provider | Email and communication templates. The provider is not a messaging provider | [33](33-forms-deep-dive.md), section B.1 |
| Waivers and terms | Texts a member accepts, one of them for SMS marketing | Consent management: it is the wording shown at capture | [33](33-forms-deep-dive.md), section B.2 |
| Registration and lead forms | Fields, a location's own questions, lead sources, a bot check | Consent management: where consent is first given | [33](33-forms-deep-dive.md), sections B.3 to B.5 |
| Cancellation request | One fixed email to the member with the location in copy | Email and communication templates | [33](33-forms-deep-dive.md), section B.6 |

**Team input needed.** Whether any of these should be in scope for a shared platform is a product decision. Two questions for the team follow from the code: is a studio expected to be told about a cancellation request in any way other than a copy of the member's email, and which system should own the wording a member accepts when giving SMS consent?

---

## What the team still has to supply

| Template area | Needed from the team |
|---|---|
| Part A | Contact person, number of tenants, countries served, links to existing documents |
| Section 4 | Real usage by customer type and integrators |
| Section 8, 9 | Their own view of what works and what does not |
| Section 12 | Volumes, peaks, growth, delivered versus failed, data source |
| Section 13 | How credits and allowances are invoiced |
| Section 15, 16 | Wishes, pain points, proposed design, what IPS should not take away |
| Section 17 | Answers to the questions in [17](17-unknowns-and-gaps.md) |
| SMS, added 18 Dec | How much traffic still uses the older Horus path, and the plan for it before Twilio Notify ends |
| WhatsApp, added 18 Dec | Whether GymSales status forwarding is switched on, and where Glofox is meant to receive it |
| Campaigns, added 18 Dec | How the member data behind audiences is filled and how old it can be |
| Consent, added 18 Dec | How many locations have a mailing list connected, and whether a subscribe there is meant to switch Glofox email consent on |

A filled copy of the original Word template can be produced from this document once the team has corrected it.
