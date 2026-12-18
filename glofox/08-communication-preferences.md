# 08 — Communication preferences

Confidence for this document: CONFIRMED unless a row says otherwise.

**Update of 18 December 2026.** Two more ways an answer can enter or leave the platform were found in the added repositories: a link with a mailing-list provider that copies subscription status into email consent, and a first-contact notice that GymSales sends on WhatsApp. They are added to the table, to section 4 and to a new section 8.

"Preferences" here means every way a person can say yes or no to being contacted, and every place that answer is stored or applied. The consent model itself is in [07](07-consent-management-deep-dive.md).

## What exists and what does not

| Preference | Status | Where |
|---|---|---|
| Opt in or out per channel (email, SMS, push, phone call, WhatsApp) | CONFIRMED | Core API consent endpoint; section 1 |
| Opt in or out per purpose (marketing, transactional) on a channel | CONFIRMED, only for locations on a non-default consent schema | [07](07-consent-management-deep-dive.md) |
| Email unsubscribe link, one-click unsubscribe, mail-to unsubscribe | CONFIRMED | Section 2 |
| SMS reply keywords (STOP, START and others) | CONFIRMED | Section 3 |
| WhatsApp reply keywords | CONFIRMED | Section 4 |
| WhatsApp first-contact notice that tells the recipient how to stop | CONFIRMED in the GymSales code, not in Glofox | Section 4 |
| Subscription status at a mailing-list provider, copied into email consent | CONFIRMED | Section 8 |
| Opt-out wording appended to SMS | CONFIRMED | Section 5 |
| Legacy single flag `receive_marketing` | CONFIRMED as still read by email and push | Section 6 |
| Quiet hours or do-not-disturb windows | CONFIRMED for one case: an instant event trigger in `automations` can be held outside 09:00 to 20:00 location time. It is a setting of the trigger, not a preference of the member. Nothing else has quiet hours | [23](23-automations-send-decisions.md), section D |
| Frequency caps per member | NOT FOUND across triggers and channels, including the services added on 18 December. One trigger does not message the same person twice inside its own window, usually 24 hours | [23](23-automations-send-decisions.md), section H |
| Preferred channel or channel fallback order | NOT FOUND |  |
| Per-topic preferences (for example class reminders yes, offers no) | NOT FOUND |  |
| Preferred language for messages | NOT FOUND as a member preference. The SMS opt-out wording lookup is fixed to English: `communications/cmd/communications/internal/repo/send_sms/repo.go:L71-L89`. Transactional email rendered by the Core API uses the location's language: `api/app/Glofox/Domain/Translation/Translator.php:L28-L68` |  |
| A member-facing preference centre page | NOT FOUND. Front-end applications were not provided |  |

`automations` applies per-workflow target limits and scheduling of its own (`automations/src/main/resources/application.properties:L44-L64`). Those are sender-side settings, not member preferences.

## 1. Direct change through the Core API

`PATCH /2.2/members/:id/consent` is the single write endpoint used by clients and by every indirect path below: `api/app/Config/routes/2.2/members.php:L33-L44`.

- Two request formats are accepted: the older boolean per channel and the newer purposes per channel. Mixing them in one request is rejected: `api/app/Glofox/Domain/Users/Http/Requests/UpdateMemberConsentRequest.php:L42-L69`.
- The endpoint answers 204 whether or not the change was stored: `api/app/Glofox/Domain/Users/Http/MembersConsentController.php:L16-L25`.
- Requester rules differ by format; see "Who may change consent" in [07](07-consent-management-deep-dive.md).

## 2. Email unsubscribe

Marketing email carries three unsubscribe mechanisms. Transactional and system email carries none.

| Mechanism | How it reaches Glofox | Evidence |
|---|---|---|
| Link in the body (`UNSUBSCRIBE_URL` token) | `GET` on the unsubscribe URL | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L375-L379`, `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L392-L416` |
| `List-Unsubscribe` header with a URL, plus `List-Unsubscribe-Post` (one-click, RFC 8058) | `POST` on the same URL by the mailbox provider | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L305-L318` |
| `List-Unsubscribe` header with a mail-to address | The reply is received by SendGrid inbound parse and posted to `/communications/v1/mailto-unsubscribe` | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L177-L234` |

### 2.1 The `communications` unsubscribe endpoint

Path: `/communications/v1/locations/{location_id}/users/{user_id}/unsubscribe?sig=…&consent=email` (`communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L29-L53`).

| Method | Behaviour | Evidence |
|---|---|---|
| `HEAD` | Returns 200, changes nothing. Exists so mail-client prefetch is harmless | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L245-L247` |
| `GET` | Shows a confirmation page when a per-location feature flag is on, or when the flag service cannot be read. When the flag is off, `GET` unsubscribes immediately | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L69-L87` |
| `POST` | Verifies the signature, requires `consent=email`, sets email consent to false through the Core API, renders a result page | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L135-L165` |

No login is needed. The link is protected by a signature: PBKDF2-SHA256 of the user ID with a configured salt (`communications/cmd/communications/internal/signature/signature.go:L10-L29`). Things to know about it:

- It covers the user ID only. The location ID and the consent type in the URL are not signed.
- It never expires and is the same for every email sent to that member.
- A default salt is present in source and replaced from configuration at start-up (`communications/cmd/communications/main.go:L198-L201`).

### 2.2 Mail-to unsubscribe

The handler reads member ID, location ID and signature from the subject (separated by `@`) or the signature from the body between `***` markers, verifies it and sets email consent to false (`communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L189-L233`). It logs the raw request and, on signature problems, the email body (`communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L181`, `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L215-L223`). On most failures it returns without writing a response body.

### 2.3 The `automations` unsubscribe endpoint

Email sent by `automations` uses a different link: `/v3/automations/unsubscribe/{userId}?sig=…` (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/UnsubscribeUriBuilder.java:L18-L28`).

A `GET` on that link unsubscribes straight away, with no confirmation step (`automations/interfaces/web/src/main/java/com/glofox/automations/interfaces/web/controllers/UnsubscribeController.java:L14-L35`, `automations/unsubscribe/src/main/java/com/glofox/automations/unsubscribe/application/commands/UnsubscribeCommandHandler.java:L35-L61`). Link scanners that follow `GET` requests can therefore unsubscribe a member. The `communications` endpoint was written to avoid exactly that, as its own code comment says.

So two unsubscribe implementations are live side by side: one in `communications` (confirmation page, one-click, mail-to) and one in `automations` (immediate). Both end in the same Core API consent update. Which emails carry which link depends on who rendered the body: `automations` substitutes its own URL into the token before it publishes (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BeeFreeEmailActionExecutor.java:L64-L69`); the headers are always added by `communications`.

```mermaid
sequenceDiagram
    participant M as Member mail client
    participant P as Mailbox provider
    participant C as communications unsubscribe
    participant A as automations unsubscribe
    participant K as Core API
    alt link rendered by communications
        M->>C: GET unsubscribe link
        C-->>M: confirmation page
        M->>C: POST confirm
        C->>K: PATCH consent email false
    else one-click header
        P->>C: POST List-Unsubscribe=One-Click
        C->>K: PATCH consent email false
    else link rendered by automations
        M->>A: GET v3 automations unsubscribe
        A->>K: update email consent false
    end
```

## 3. SMS keywords

Keywords are fixed in code. Opt-out: STOP, STOPALL, UNSUBSCRIBE, CANCEL, END, QUIT. Opt-in: START, YES, UNSTOP (`communications/cmd/communications/internal/model/sms.go:L22-L25`).

### 3.1 Current path in `communications`

| # | What happens | Evidence |
|---|---|---|
| 1 | Twilio posts the inbound message to the location's inbound URL, set on the messaging service when it was created | `communications/cmd/communications/internal/twilio/messaging_service.go:L16-L66` |
| 2 | The Twilio signature is validated with the location's auth token, **only when the environment is `platform`** | `communications/cmd/communications/internal/usecases/webhook/auth.go:L119-L129` |
| 3 | Members are found by phone number and location | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L160-L173` |
| 4 | The body is upper-cased and compared with the keyword lists. It is **not trimmed**, so "STOP " with a trailing space is not a keyword | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L248-L258` |
| 5 | The purposes to change are chosen from the messaging service that received the reply (marketing, transactional or mixed) and the location's schema | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/sms_consent.go:L38-L80` |
| 6 | Consent is updated through the Core API | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/sms_consent.go:L20-L36` |
| 7 | The inbound message is stored for the conversation view | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L180-L201` |

A reply to the marketing sender changes marketing consent; a reply to the transactional sender changes transactional consent. If the receiving service cannot be matched to the location's configuration, or the location has no schema, the consent update is skipped with a log line and the handler still succeeds (`communications/cmd/communications/internal/usecases/webhook/inbound_sms/sms_consent.go:L38-L67`).

Shared short codes (one corporate group in New Zealand) use a separate route keyed by Twilio sub-account, and resolve the member across that group's locations: `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L132-L158`.

### 3.2 Older path in the Core API

`/2.2/webhooks/:branchId/twilio` still exists (`api/app/Config/routes/2.2/webhooks.php:L14-L23`). It is authorised by a shared secret in the query string rather than a Twilio signature (`api/app/Glofox/Domain/Webhooks/Http/Requests/TwilioWebhookRequest.php:L22-L25`), recognises the same keywords, and sets SMS consent for every member with that phone number in the branch (`api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L79-L115`).

Which path Twilio calls for a given location depends on the inbound URL configured on its Twilio resources. That is runtime configuration; see [17](17-unknowns-and-gaps.md).

### 3.3 Carrier-level opt-out

Twilio can also block messages to numbers that replied STOP, independently of Glofox. No code reads or manages that list. Not found in the analysed repositories.

## 4. WhatsApp keywords

Same keyword lists. The body is trimmed and upper-cased, then every WhatsApp purpose in the location's schema is set (`communications/cmd/communications/internal/usecases/webhook/inbound_whatsapp/service.go:L57-L148`). Details in [06](06-whatsapp-deep-dive.md).

**How the member learns the keyword.** Glofox adds no opt-out wording to a WhatsApp message (keyword search of the WhatsApp send code and the GymSales client in `communications` for opt-out, suffix, unsubscribe and STOP: no hits). GymSales, which sends the message, puts a notice of its own in front of the first message a location sends to a phone number: it says the recipient has consented to WhatsApp messages from that business and can reply STOP (`gymsales/app/models/external_whatsapp.rb:L126-L130`, `gymsales/app/models/template.rb:L29`). The text is fixed in GymSales code. GymSales does not interpret the reply; it passes every text reply to Glofox, where the keyword handling above runs (`gymsales/app/workers/external_incoming_whatsapp_worker.rb:L33-L42`). If the notice template is missing in GymSales, the business message is sent without a notice (`gymsales/app/models/external_whatsapp.rb:L140-L145`). See [28](28-gymsales-side-of-whatsapp.md), section D.

## 5. Opt-out wording on outbound SMS

Before an SMS is sent, a suffix is appended when the location's configuration asks for it: an opt-out sentence for marketing messages, a standard-rates sentence otherwise. The text comes from the Core API dictionary for the location (`communications/cmd/communications/internal/repo/send_sms/repo.go:L71-L89`). Horus does the same on its path (`horus/app/src/messages/services/messageService.ts:L58-L75`).

## 6. The legacy `receive_marketing` flag

Still read at send time in two places:

| Channel | Rule | Evidence |
|---|---|---|
| Email | Used only when `consent.email.active` is not set | `communications/cmd/communications/internal/model/member.go:L168-L184` |
| Push | Either `receive_marketing` or `consent.push.active` being true allows a marketing push | `communications/cmd/communications/internal/usecases/sendpush/service.go:L307-L314` |

For push this means a member who turned off push consent but still has `receive_marketing=true` keeps receiving marketing pushes. Whether such records exist is a data question.

## 7. Where each opt-out ends up

```mermaid
flowchart LR
    A["Member app or web portal"] --> EP
    B["Dashboard staff"] --> EP
    C["Email link, one-click, mail-to<br/>communications"] --> EP
    D["Email link<br/>automations"] --> EP
    E["SMS keyword<br/>communications webhook"] --> EP
    F["SMS keyword<br/>Core API webhook"] --> SVC
    G["WhatsApp keyword<br/>communications webhook"] --> EP
    H["Mailing-list bulk sync<br/>notifier-pusher"] --> EP
    I["Mailing-list webhook<br/>Core API"] --> SVC
    EP["Core API<br/>PATCH members consent"] --> SVC["Core API consent service"]
    SVC --> COMMS["communications consent service<br/>purposes, history"]
    SVC --> USERS[("users.consent")]
```

Every path funnels into the Core API consent service. That makes the Core API a single point of failure for opt-outs: if it or its call to `communications` fails, an unsubscribe is lost, and several callers do not surface the failure (sections 1 and 2.2).

One writer found on 18 December does not use this funnel, and it is not an opt-out path: registration in the `users` service sets the first consent values on the member record and then calls `communications` directly. See [07](07-consent-management-deep-dive.md), section C.5.

## 8. Mailing-list status copied into email consent

A location can connect a mailing list at an outside provider. `notifier-pusher` and a Core API webhook keep the two sides in step in both directions. The full description is in [26](26-notifier-pusher-and-horus-sms.md), section E.

| Direction | What happens | Evidence |
|---|---|---|
| Glofox to the list | When a member is created or updated, the member is written to the list as subscribed or unsubscribed. "Subscribed" means the member's email consent flag is true, or, when that flag is not set, the older marketing flag | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L51-L71`, `glofox/packages/notifier-pusher/src/Domain/User/User.ts:L12-L20` |
| The list to Glofox, at once | The provider calls a Core API webhook on a subscribe or an unsubscribe. For every member with that email address whose location uses that list, email consent is set on or off | `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L24-L77`, `glofox/packages/notifier-pusher/src/Infra/Http/MailchimpWebhookHttpClient.ts:L15-L51` |
| The list to Glofox, in bulk | On a "sync users" action, list members are read 100 at a time and, for each one matched by email address, the Core API consent endpoint is called with email consent set to true for "subscribed" and false for anything else. No publisher of that action was found | `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L108-L202`, `glofox/packages/notifier-pusher/src/Infra/Http/MemberConsentHttpClient.ts:L14-L29` |
| Failures | A failed write to the list and a failed bulk sync are logged as warnings. Nothing retries | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L76-L77`, `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L196-L197` |

Two consequences. An unsubscribe made in an email sent from the mailing-list provider reaches Glofox through the webhook and switches email consent off. And the link can turn email consent **on**: a subscribe event at the provider, whoever caused it, sets email consent to true for the matching members. The webhook is shown in the diagram of section 7: it enters the Core API consent service directly, not through the member consent route.

## Gaps to confirm with the owning team

| Topic | Why it matters |
|---|---|
| Is the unsubscribe confirmation flag on for all locations? | With it off, `GET` unsubscribes immediately |
| Are `automations` unsubscribe links still issued? | `GET` unsubscribes immediately with no confirmation |
| Is the Core API Twilio webhook still configured anywhere? | It bypasses signature validation |
| Signature lifetime and scope for unsubscribe links | A leaked link works forever |
| Is carrier-level STOP handling enabled on the Twilio messaging services? | Decides whether Glofox consent and the carrier block list can disagree |
| How many locations have a mailing list connected, and is a subscribe at the provider meant to switch Glofox email consent on? | The webhook does that today (section 8) |
| Is the bulk "sync users" action still used? | No publisher of it was found in the analysed repositories |
| Does the wording of the GymSales first-contact notice match how each location collects WhatsApp consent? | The notice states that the recipient consented. Its text is fixed in another product's code (section 4) |
