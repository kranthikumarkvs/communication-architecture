# 00 — Executive summary

*Corrected on 17 December 2026. The first version wrongly said that no quiet hours existed and described coverage of the five repositories as complete. The changes are listed under Corrections in the [README](README.md).*

*Extended on 18 December 2026. Eight more Glofox repositories and the WhatsApp path of GymSales were read. Four of the gaps named in the first version are closed and ten are narrowed. The section "What the added repositories changed" below is the quickest way to see the difference; statements elsewhere in this summary that changed are marked "18 Dec".*

*Extended again on 18 December 2026, in a second pass: in-app, chat, voice, video and form-related communication. See "What the second pass of 18 December added" below and the deep dives [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md).*

## The short version

Glofox has one Go service, **`communications`**, that owns outbound delivery for all four channels on the current path. Senders reach it the same way: publish a command to one SNS topic, which fans out to one SQS queue per channel. The service checks consent, resolves tenant configuration, calls the provider, and records what it can. Older paths that bypass it still exist in code; how much traffic they carry is unknown.

Around that core sit four other repositories:

- **`automations`** (Java) decides *when* to send. It owns workflows, triggers and campaigns, and only publishes commands.
- **`api`** (PHP monolith, "Core API") still owns the user record, the legacy consent fields and transactional email triggers. It is service-level deprecated.
- **`horus`** (TypeScript) is the legacy SMS service. It still owns SMS credit top-ups and SMS reporting.
- **`gopkg`** (Go monorepo) contains **Desk**, the internal support tool backend, which still holds part of the SMS sender registration logic.

Nine more were read on 18 December 2026:

- **`users`** and **`auth-v2`** (Go) publish email commands of their own: the password-reset email, and sign-in and verification codes on a priority queue. `users` also stores a member's push device and writes consent at registration.
- **`glofox`** (TypeScript monorepo) holds **`notifier-pusher`**. It is not a notification sender in the usual sense. It passes events to partners, a mailing-list provider and GymSales, and it sends the SMS of the older Horus path.
- **`member-aggregate`** (Go, with `audiences`) decides who is in a campaign audience.
- **`gf-app-infra`** and **`gf-cloudwatch-alarms`** define the queues, topics, databases and alarms.
- **`gf-routing-infra`** and **`gf-v3-infra`** define the gateways and which service answers each path.
- **`gymsales`**, another product, is the far side of WhatsApp. Only that path was read.

```mermaid
flowchart LR
    subgraph Initiators
        AUTO["automations<br/>workflows, campaigns"]
        CORE["api (Core API)<br/>transactional email"]
        DASH["Dashboard and apps<br/>staff sends"]
        HORUS["horus<br/>legacy SMS"]
        UA["users, auth-v2<br/>password reset, sign-in codes"]
    end
    TOPIC(["SNS commands topic"])
    subgraph COMMS["communications repository"]
        API["communications<br/>HTTP API"]
        WORK["communications<br/>queue consumers"]
        PUSHSVC["push-notifications"]
        REPORTS["communications-reports"]
    end
    AUTO --> TOPIC
    CORE --> TOPIC
    UA --> TOPIC
    DASH --> API --> TOPIC
    TOPIC --> WORK
    WORK --> SG["SendGrid"]
    WORK --> TW["Twilio"]
    WORK --> GS["GymSales<br/>WhatsApp"]
    GS -- "sends through" --> TW
    WORK --> EVT(["SNS events topic"]) --> PUSHSVC
    PUSHSVC --> FCM["Firebase FCM"]
    PUSHSVC --> APNS["Apple APNs"]
    SG -. events webhook .-> API
    TW -. status and inbound webhooks .-> API
    GS -. inbound webhook .-> API
    API --> WH(["SNS webhooks topic"]) --> REPORTS
    HORUS -- "SMS_TRIGGERED" --> EVT
    EVT --> NP["notifier-pusher"]
    NP -- "older SMS path,<br/>Twilio Notify" --> TW
    NP --> PART["Partners,<br/>mailing-list provider"]
```

## Capabilities found

| Capability | Status in code | Provider | Owning repository | Deep dive |
|---|---|---|---|---|
| Email | CONFIRMED | SendGrid (v3 Mail Send REST) | `communications` | [04](04-email-deep-dive.md) |
| SMS send | CONFIRMED. Two send paths (18 Dec) | Twilio (one sub-account per location). The older Horus path uses Twilio Notify | `communications`; `horus` and `glofox` (`notifier-pusher`) for the older path | [03](03-sms-deep-dive.md), [26](26-notifier-pusher-and-horus-sms.md) |
| SMS inbound and conversations | CONFIRMED | Twilio webhooks | `communications` | [03](03-sms-deep-dive.md) |
| SMS sender registration | CONFIRMED, split across two repositories | Twilio | `communications` and `gopkg` (Desk) | [03](03-sms-deep-dive.md) |
| SMS credits | CONFIRMED, split across three repositories | none (internal ledger) | `communications`, `horus`, `gopkg` | [03](03-sms-deep-dive.md) |
| Push notifications | CONFIRMED. The device is stored by `users`; staff group push is served by the Core API in production (18 Dec) | Firebase FCM and Apple APNs | `communications` (`push-notifications` binary), `users`, `api` | [05](05-push-notifications-deep-dive.md) |
| WhatsApp | CONFIRMED as a bridge. The provider behind it is Twilio (18 Dec) | GymSales HTTP API, then Twilio | `communications`; `gymsales` for the far side | [06](06-whatsapp-deep-dive.md), [28](28-gymsales-side-of-whatsapp.md) |
| Consent management | CONFIRMED. More writers found on 18 Dec | none | `communications` and `api`; also written by `users` and through a mailing-list link | [07](07-consent-management-deep-dive.md) |
| Preferences and unsubscribe | CONFIRMED | SendGrid inbound parse for mail-to unsubscribe | `communications`, `automations`, `api` | [08](08-communication-preferences.md) |
| Templates | CONFIRMED, as six separate mechanisms | BeeFree (email designer), GymSales (WhatsApp) | `communications`, `automations`, `api`, `horus` | [20](20-communication-templates-deep-dive.md) |
| Email delivery insights | CONFIRMED | SendGrid event webhook | `communications` (`communications-reports` binary) | [04](04-email-deep-dive.md) |
| Content moderation | CONFIRMED, behind a feature flag | Azure OpenAI | `communications` | [22](22-announcements-and-supporting-capabilities.md) |
| In-app announcements | CONFIRMED; pull-based, nothing is sent | none | `communications` | [22](22-announcements-and-supporting-capabilities.md) |
| Sign-in and verification code email (18 Dec) | CONFIRMED, on a priority queue | SendGrid, through `communications` | `auth-v2` | [27](27-users-auth-and-audience-services.md) |
| Audiences for campaigns (18 Dec) | CONFIRMED | none | `member-aggregate` | [27](27-users-auth-and-audience-services.md) |
| Partner webhooks and mailing-list link (18 Dec) | CONFIRMED | Mailchimp; partner endpoints | `glofox` (`notifier-pusher`), `api` | [26](26-notifier-pusher-and-horus-sms.md) |
| Electronic agreements, waivers and terms (18 Dec, second pass) | CONFIRMED. Glofox sends the three emails; the signing provider is told not to email | PandaDoc for signing; SendGrid for the emails | `gopkg` (agreements service), `api` | [33](33-forms-deep-dive.md) |
| Online classes: join link in the booking email (18 Dec, second pass) | CONFIRMED up to the link. The service behind the link was not provided | None in the analysed code | `api`; `gopkg` for the installer | [32](32-video-deep-dive.md) |
| Staff tasks created by automations (18 Dec, second pass) | CONFIRMED up to the call. The task-management service was not provided | None | `automations` | [29](29-in-app-deep-dive.md) |
| Call logging on a lead (18 Dec, second pass) | CONFIRMED. Nothing places or tracks calls | None | `api` | [31](31-voice-deep-dive.md) |
| Registration questions, lead sources and a bot check (18 Dec, second pass) | CONFIRMED on the server side. The forms are in front ends that were not analysed | Google reCAPTCHA | `api`, `users` | [33](33-forms-deep-dive.md) |
| Cancellation-request email (18 Dec, second pass) | CONFIRMED. What publishes the command was not found | SendGrid, through `communications` | `automations` | [33](33-forms-deep-dive.md) |
| Support tools for studio staff (18 Dec, second pass) | CONFIRMED. Not a channel to members | Intercom, Zendesk | `glofox` (`notifier-pusher`), `api`, `gopkg` | [30](30-chat-deep-dive.md) |

## The findings that matter most

1. **One contract ties the platform together.** A generated library, `message-libs-go`, defines every topic, queue and event schema. Eight queues feed the `communications` consumers. See [15](15-cross-repository-dependencies.md).
2. **Consent is checked twice for automated sends.** `automations` asks `communications` for consent over HTTP before publishing, then `communications` checks again when it consumes the command. Staff sends are checked once. See [07](07-consent-management-deep-dive.md).
3. **Consent rules differ per channel.** SMS and WhatsApp use the schema-based consent service. Email and push read the Core API member record directly. Transactional email is never consent-checked. See [07](07-consent-management-deep-dive.md).
4. **Consent lives in two places and is kept in step by hand-written sync.** The Core API user document holds a legacy per-channel flag. `communications` holds a purpose-level record. The Core API calls `communications` on every change, and `communications` sends commands back for bulk changes. A failed update still returns success to the client, and the rule for who may change consent differs by request format. See [07](07-consent-management-deep-dive.md).
5. **WhatsApp is not a direct Meta or Twilio integration.** Glofox calls GymSales, which owns templates, conversations and delivery. Glofox adds consent, a monthly allowance and an overage switch. *18 Dec: behind GymSales the provider is Twilio.*
6. **Tenant email identity is hardcoded.** Three corporate customers have their own SendGrid sub-user, sender addresses and webhook key written into Go constants. Everyone else shares one customer sub-user.
7. **At-least-once delivery with no deduplication in `communications`.** A queue redelivery after a successful provider call can send an SMS or email twice. Only WhatsApp reuses an idempotency key, and only within one handler run. `automations` does check, before it requests a message, whether the same trigger or campaign message already reached that recipient; that guard sits upstream and does not cover a redelivery inside `communications`. See [12](12-reliability-and-error-handling.md) and [23](23-automations-send-decisions.md). *18 Dec: GymSales does not read the idempotency key, so WhatsApp is not protected either.*
8. **Volume and timing controls are few, and most sit in `automations`.** No rate limiting and no per-member frequency cap was found by searching all five repositories. Quiet hours exist for one case only: an event-driven automation can be held outside 09:00 to 20:00 location time. A workflow trigger that matches more recipients than a fixed limit is cancelled. The other volume controls are the SMS credit balance and the WhatsApp monthly allowance. See [23](23-automations-send-decisions.md). *18 Dec: the added services have two request limits (password reset, second sign-in factor) and the public gateway has one default throttle; still no per-member frequency cap.* *Corrected on 17 December 2026: the first version said that no quiet hours existed and that credits and the allowance were the only volume controls.*
9. **Message history is partial.** SMS has a full transaction ledger. Email is stored only for four staff-initiated source types. The push in-app feed expires after 14 days according to a code comment; the push delivery log has no stated retention. WhatsApp history lives in GymSales. *18 Dec: confirmed, with the message text; no clean-up job was found there.*
10. **Legacy paths are still present.** The Core API can fall back to direct SendGrid SMTP and still declares a Twilio webhook and push routes. Horus still exposes SMS send endpoints. Desk still talks to Twilio through its own client. *18 Dec: the Horus SMS path is complete and deployed; `notifier-pusher` is its sender.*
11. **Many "not sent" outcomes are silent.** No consent, a blocked email domain, an ineligible push recipient or a WhatsApp rejection all acknowledge the command without a record. The email send API answers OK even when it failed to queue a recipient. See [12](12-reliability-and-error-handling.md).
12. **Personal data reaches logs and traces, and some routes rely on network placement for protection.** Phone numbers, message text, device tokens and staff records are logged in several places; one push route has no authentication middleware; webhook signature checks depend on an environment name. These are observations from reading code, not tested vulnerabilities. See [14](14-security-and-compliance.md).

## What the added repositories changed (18 December 2026)

13. **There are two SMS send paths, and both are deployed and routed in production.** The newer one runs inside `communications`. The older one starts in Horus and is sent by `notifier-pusher` through Twilio Notify, with different retry, refund and consent behaviour. Twilio has announced an end date for Notify (external source, cited in [26](26-notifier-pusher-and-horus-sms.md), section D.3). How much traffic the older path carries is a measurement that code cannot give.
14. **A failing command gets two attempts, about two minutes apart.** After that it sits in a dead-letter queue for 14 days, and no code that replays a `communications` dead-letter queue was found. Six of the nine `communications` queues have alarms. The WhatsApp, email-to-address and new-member queues have none. See [24](24-messaging-infrastructure-and-alerting.md).
15. **The gateways do not authenticate users, and the route table decides which implementation is live.** Every service protects itself. In production, the message-template, consent, registration and staff group-push paths still go to the Core API although newer implementations exist; announcements have moved. See [25](25-gateway-routing-and-exposure.md).
16. **WhatsApp reaches members through GymSales and then Twilio.** GymSales enforces the 24-hour session rule, stores the message text, sends a consent notice of its own before the first message to a recipient, and does not read the idempotency key Glofox sends. Delivery statuses exist in GymSales but have no receiving route in `communications` at the analysed commit. See [28](28-gymsales-side-of-whatsapp.md).
17. **A priority email queue exists in production and one service uses it.** `auth-v2` sends sign-in and verification codes on it. Password-reset, welcome and booking emails share the normal queue with campaigns. See [27](27-users-auth-and-audience-services.md).
18. **Consent has more writers than the first version found, and a third copy.** A mailing-list provider's webhook can switch a member's email consent on as well as off. Registration in `users` saves the member even when its consent sync fails. Audience counts read a separate copy that treats "no record" as consent. See [07](07-consent-management-deep-dive.md), sections C.5 and C.6.
19. **Campaign audiences come from a copy of member data whose age is unknown.** `member-aggregate` only reads it; what fills it is not in the analysed repositories. Audiences do not filter on consent; that happens later. See [27](27-users-auth-and-audience-services.md), section D.
20. **Secrets and one-time values travel further than the first version showed.** An internal `communications` route returns each location's Twilio auth token to any holder of the shared API key. Sign-in codes and password-reset links are inside commands on a topic that production archives (PARTIALLY VERIFIED). Alarm webhook addresses are in plain text in the alarm repository. These are observations from reading code and definitions, not tested vulnerabilities. See [14](14-security-and-compliance.md).
21. **Member data leaves the platform through more doors.** `notifier-pusher` posts whole member records to GymSales and to subscribed partners, writes members to a mailing list, and logs much of what it handles. See [26](26-notifier-pusher-and-horus-sms.md), section G.
22. **Alarm coverage is uneven.** No alarm was found in the alarm repository for the `horus`, `users`, `member-aggregate` or `auth-v2` services, or for the dead-letter queues of `notifier-pusher`. Another monitoring tool may cover them; that is not visible in code. See [24](24-messaging-infrastructure-and-alerting.md), section H.

## What the second pass of 18 December added

Asked whether in-app, chat, voice, video and form-related communication had been missed. The earlier documents held them only in fragments: one line for the agreement emails, one for phone calls, a short section for announcements. The second pass read the code behind each of them. Each of the five areas now has a deep dive of its own, in the same form as the channel deep dives.

| Area | What the code contains | Not found in the analysed repositories | Deep dive |
|---|---|---|---|
| In-app | A notification feed for the member, announcements, a two-way conversation view for staff, and staff tasks that an automation can create | A message centre with read state, banners or pop-ups, guided tours | [29](29-in-app-deep-dive.md) |
| Chat | Staff and a member exchange SMS and WhatsApp messages in a conversation view. Glofox's own support tools receive staff and location records | Live chat, a chat widget, chat between members, a chatbot | [30](30-chat-deep-dive.md) |
| Voice | Staff log a call on a lead. An automation can create a "Call" task for staff. "Phone call" is a consent channel | Anything that places, receives, records or measures a call | [31](31-voice-deep-dive.md) |
| Video | Online classes: a join link for each member in the booking confirmation email. A YouTube link on an announcement | Video calls, hosting of video, a library of recorded classes | [32](32-video-deep-dive.md) |
| Forms | Electronic agreements signed through a document provider, waivers and terms, registration fields with a location's own questions, lead source capture, a bot check, cancellation-request emails | A form builder, surveys, lead-capture pages | [33](33-forms-deep-dive.md) |

23. **There is no chat, voice or video channel in the analysed code.** The nearest thing to chat is the staff conversation view over SMS and WhatsApp. For voice, staff can record that a call happened and an automation can ask staff to make one; nothing dials. For video, a class can be online and the member receives a join link by email.
24. **Forms reach members mostly as documents to sign.** Electronic agreements go through a document provider, PandaDoc. Glofox sends the signature request and the confirmation itself and tells the provider to stay silent. This path has six alarm definitions, more than any send path in `communications`.
25. **Two links sent to members carry no expiry.** The signature link names the member, location and document and has no token; the route behind it is public. The online class link is protected by a hash that never changes. What the pages behind them check was not visible. Both are listed for review in [14](14-security-and-compliance.md).
26. **An automation can create a task for staff in place of a message.** The task goes to a task-management service whose code was not provided, so whether anyone is notified is unknown.
27. **A member's cancellation request produces one email, to the member, with the studio in copy.** The template is a fixed file in `automations`. What publishes the request was not found in the analysed repositories.
28. **Eight more services or pages are visible by name only**, among them the live class link service, task management, a sign-up service, a GoHighLevel integration and an external CRM integration. See [17 §21](17-unknowns-and-gaps.md) and §24 to §27.

## What the transcript said versus what the code shows

| Transcript statement (16 Dec 2026) | Code | Verdict |
|---|---|---|
| All email is sent through `communications`; sending was removed from Core API | Core API publishes to `communications` first, but keeps a direct SendGrid SMTP fallback when that publish fails: `api/app/Glofox/Domain/Transactional/Sender.php:L91-L101` | PARTIALLY VERIFIED. The fallback path still exists in code. |
| Email uses generic sub-accounts split by traffic type, marketing versus non-marketing | The SendGrid key is chosen by `sub_user_type` and corporate ID. `is_marketing` does not influence it: `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210` | Differs in detail. |
| Three enterprise customers have custom email domains, set up manually | Three corporate IDs are hardcoded, one of them a placeholder marked "on hold": `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L26-L39` | CONFIRMED |
| Push was migrated into `communications`; a few endpoints remain in the monolith | A `push-notifications` binary serves legacy routes; Core API still declares push routes: `api/app/Config/routes/2.3/notifications.php:L7-L10` | CONFIRMED |
| SMS sending moved from Horus into `communications` this quarter | Full send path exists in `communications`. Horus still exposes send endpoints that publish `SMS_TRIGGERED`, and `notifier-pusher` sends those messages through Twilio Notify: `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72` | CONFIRMED that both exist, are deployed and are routed (18 Dec). Which one production traffic uses is a measurement, not a code question. |
| SMS registration is mostly in `communications`, some still in Desk (`gopkg`) | Both are present. Desk also proxies to `communications`: `gopkg/cmd/desk/usecases/communications/http.go:L24-L45` | CONFIRMED |
| One Twilio sub-account per location | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L630-L647`. Exception: a shared account for one corporate group in New Zealand | CONFIRMED with one exception |
| WhatsApp reuses the GymSales implementation | `communications/cmd/communications/internal/gymsales/client.go:L22-L28`. GymSales sends through Twilio: `gymsales/app/workers/external_whatsapp_sender_worker.rb:L95-L96` | CONFIRMED (far side read 18 Dec) |
| Twilio is used from six places in code | Six found in the analysed repositories: `communications`, `gopkg` Desk, `horus`, `api`, `notifier-pusher`, `gymsales` | CONFIRMED as a count (18 Dec). Whether they are the same six is not confirmed. See [17 §16](17-unknowns-and-gaps.md) |
| WhatsApp usage is tracked in Glofox with a monthly limit and configurable overage | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L465-L515` | CONFIRMED |
| Consent uses regional schemas, supports transactional consent, and the monolith orchestrates | `communications/cmd/communications/internal/usecases/consent/service.go:L132-L139` and `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L75-L109` | CONFIRMED |
| Automations talks to communications through SQS queues and commands | SNS topic then SQS: `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java:L47-L81` | CONFIRMED |

## Biggest unknowns

Status on 18 December 2026. Three of the five unknowns in the first version are answered: `notifier-pusher` ([26](26-notifier-pusher-and-horus-sms.md)), production queue configuration ([24](24-messaging-infrastructure-and-alerting.md)) and most of the GymSales internals ([28](28-gymsales-side-of-whatsapp.md)). What remains:

| Unknown | Why it matters | Detail |
|---|---|---|
| How much traffic each SMS path carries | Both are deployed. The older one depends on a provider product with an announced end date | [17 §2](17-unknowns-and-gaps.md) |
| Volumes and peak load | Not derivable from source | [17 §9](17-unknowns-and-gaps.md) |
| The data pipeline behind audiences | Decides who is considered for a campaign, and how soon a change to a member is seen | [17 §20](17-unknowns-and-gaps.md) |
| Retention, and erasure of a member's data | Most stores have no retention rule in code or definitions. Copies now known outside the main stores (a mailing list, GymSales, partners, the topic archive) have no erasure path in the analysed code | [17 §14](17-unknowns-and-gaps.md), [17 §22](17-unknowns-and-gaps.md) |
| Runtime configuration | Feature-flag values, which locations use a mailing list or a partner webhook, whether GymSales status forwarding is on | [17 §8](17-unknowns-and-gaps.md) |
| Services seen but not provided | `php-parity`, `bulk-updates`, a CRM consumer of consent events. Added in the second pass: the live class link service, task management, a sign-up service, a GoHighLevel integration, an external CRM integration | [17 §21](17-unknowns-and-gaps.md), [17 §24](17-unknowns-and-gaps.md), [17 §25](17-unknowns-and-gaps.md) |

## What this means for a shared platform

- The extraction seam already exists. Anything that can publish the four send commands and answer one consent query could replace the delivery layer without touching `automations`.
- The seam has more publishers than the first version listed. `users` and `auth-v2` publish email commands too, and the priority attribute on sign-in codes is part of the contract a replacement would have to honour (18 Dec).
- SMS has to be treated as two systems until the older path is retired. It has its own sender, its own Twilio product and an external deadline (18 Dec).
- WhatsApp crosses a product boundary. Session rules, template approval, message storage and a consent notice live in GymSales, so a shared platform inherits either that dependency or the work to replace it (18 Dec).
- Consent is the hardest part to extract. It is coupled to the member record in the Core API and to an older request format that is still accepted. The IPS template itself schedules consent last.
- Tenant provisioning (Twilio sub-accounts, sender registration, email domains) is a separate problem from sending and is the least uniform part of the codebase.
