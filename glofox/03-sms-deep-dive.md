# 03 — SMS deep dive

Confidence for this document: CONFIRMED for everything inside `communications`, `horus`, `gopkg` and, since 18 December 2026, `notifier-pusher`.

**Update, 18 December 2026.** The older Horus path is now traced to the provider. Its sender is `notifier-pusher`, which calls Twilio Notify. Section D.5 is rewritten, and the full description is in [26](26-notifier-pusher-and-horus-sms.md). The queue settings behind the retries are in [24](24-messaging-infrastructure-and-alerting.md).

## A. Functional overview

**What it does.** Lets a location text its members and leads, receive their replies, see delivery outcomes, and stay inside the registration rules of each country.

**Why it is the most complex channel.** SMS has two separate worlds, as the transcript says and the code confirms:

1. *Sending*: check consent, charge credits, call Twilio, record the result.
2. *Registration*: create a Twilio sub-account for each location, obtain a sender the country allows (alphanumeric sender, toll-free number, mobile number, short code or A2P 10DLC campaign), and track approval.

**Who initiates a send.**

| Initiator | How | Marks the message as |
|---|---|---|
| Staff in dashboard or pro app | `POST /communications/v1/sms/send` | `MANUAL_SMS` |
| Automation workflow | `SendSMSV1` command, initiator `WORKFLOW` | `AMPLIFY_SMS` or none |
| Automation campaign | `SendSMSV1` command, initiator `CAMPAIGN` | `MANUAL_SMS` |
| Older path | Horus `POST /branches/:branchId/messages` publishes `SMS_TRIGGERED`; `notifier-pusher` sends it through Twilio Notify | Marketing or transactional, in the event |

**Business scenarios supported by code.** Marketing and transactional sends with different Twilio messaging services, automatic opt-out wording, pay-per-segment credits, two-way conversations with unread tracking, STOP and START keyword handling, delivery receipts, and country-specific sender registration.

**Tenant interactions.** A location must have the SMS feature enabled, a `message_configs` document with Twilio credentials, and a positive credit balance. Support staff set these up through Desk.

## B. Technical architecture

| Component | Repository | Role | Evidence |
|---|---|---|---|
| SMS API handler | `communications` | Validates the staff request, stamps request ID and initiator | `communications/cmd/communications/internal/usecases/sendsms/apihandler.go:L37-L85` |
| Publish service | `communications` | One `SendSMSV1` per recipient to SNS | `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L34-L73` |
| SMS queue consumer | `communications` | Reads `communications-send-sms-<env>` | `communications/cmd/communications/internal/queue/smsconsumer.go:L50-L82` |
| Command handler | `communications` | Validates the event, maps outcomes to acknowledge or retry | `communications/cmd/communications/internal/usecases/sendsms/handler.go:L37-L66` |
| Send service | `communications` | The whole send algorithm | `communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198` |
| Message configuration service | `communications` | Reads and provisions per-location Twilio setup | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L183-L272` |
| Twilio client | `communications` | Wraps the Twilio Go SDK | `communications/cmd/communications/internal/twilio/sms.go:L58-L74` |
| Consent service | `communications` | Answers marketing and transactional status | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L26-L61` |
| Webhook handler | `communications` | Status callbacks, inbound messages, registration events | `communications/cmd/communications/internal/usecases/webhook/handler.go:L106-L117` |
| Conversations service | `communications` | Builds a two-way thread per member | `communications/cmd/communications/internal/usecases/conversations/service.go:L83-L135` |
| Credit top-ups and bundles | `horus` | Purchases credits, exposes balance and reports | `horus/app/src/messages/domain/messageCreditManager.ts:L13-L35` |
| Desk SMS use cases | `gopkg` | Support-staff tooling for enablement and sender setup | `gopkg/cmd/desk/usecases/sms/http.go:L38-L110` |
| Desk Twilio client | `gopkg` | A second, independent Twilio integration | `gopkg/pkg/clients/sms/interfaces/twilio/client.go:L73-L74` |
| Twilio runtime of `notifier-pusher` | `glofox` | Sender of the older Horus path. A third Twilio integration, on the Notify product | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L28-L89` |
| Phone formatting at registration | `users` | Writes the international-format number that the send service reads | `users/cmd/users/internal/users/phone_number.go:L10-L52` |

```mermaid
flowchart TB
    subgraph Callers
        DASH["Dashboard / pro app"]
        AUTO["automations"]
        DESKUI["Desk UI"]
    end
    subgraph communications
        SMSAPI["sendsms API handler"]
        PUB["SNS publisher"]
        CONS["SMS queue consumer"]
        SVC["sendSMSService"]
        CFG["messageconfiguration service"]
        CONSENT["consent service"]
        WH["webhook handler"]
        CONV["conversations service"]
    end
    subgraph Stores
        CORE[("Core DB<br/>message_configs, message_credits,<br/>message_transactions, message_reports,<br/>message_credit_audits, users")]
        COMMDB[("Communications DB<br/>sms_inbound_messages,<br/>sms_latest_messages")]
        DESKDB[("Desk DB<br/>twilio_bundles,<br/>sms_country_configurations")]
    end
    TW["Twilio"]
    COREAPI["Core API"]

    DASH --> SMSAPI --> PUB
    AUTO --> PUB
    PUB --> CONS --> SVC
    SVC --> CFG --> CORE
    SVC --> CONSENT
    SVC --> COREAPI
    SVC --> CORE
    SVC --> TW
    TW -. "status, inbound, registration webhooks" .-> WH
    WH --> CORE
    WH --> COMMDB
    WH --> DESKDB
    DASH --> CONV --> TW
    CONV --> COMMDB
    DESKUI --> DESK["gopkg / desk"]
    DESK --> CFG
    DESK --> TW
    DESK --> HORUS["horus"] --> CORE
```

## C. End-to-end workflow: sending

### C.1 Staff send (synchronous part)

| # | What happens | Method | Data | Sync? | On failure |
|---|---|---|---|---|---|
| 1 | Route requires a staff role and a matching branch | `setupRoutes` `communications/cmd/communications/internal/usecases/sendsms/apihandler.go:L37-L43` | JWT | sync | 401 or 403 from middleware |
| 2 | Body decoded; `request_id` taken from `X-Request-Id` or `X-Glofox-Request-Id`; `initiator_id` taken from the JWT user | `SendSms` `communications/cmd/communications/internal/usecases/sendsms/apihandler.go:L56-L85` | `user_ids[]`, `location_id`, `content`, `is_marketing`, `context_data` | sync | 400 on invalid input |
| 3 | One `SendSMSV1` published per user ID | `processPublishing` `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L47-L73` | command with interaction type `MANUAL_SMS` | sync | Any failed publish returns HTTP 500 after attempting all recipients (`communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L34-L43`) |
| 4 | SNS delivers to the SMS queue | Topic `glofox-communications-commands-topic-<env>`: `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/SendSMSV1Json.go:L19-L20` | attribute `event=SendSMSV1` | async | Subscription and redrive are infrastructure, not in repository |

A 200 response therefore means *queued*, not *sent*. A partial publish failure returns 500 even though some recipients were queued; a client retry would queue those recipients again.

### C.2 Automated send

`automations` resolves merge tags, checks consent, then publishes the same command. Marketing sends need marketing consent, everything else needs transactional consent: `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/sms/SMSActionExecutor.java:L77-L97`. The request ID comes from the trace context or a new UUID, and the initiator is the literal `CAMPAIGN` or `WORKFLOW`: `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/sms/SMSActionExecutor.java:L125-L153`.

### C.3 Consume and send (asynchronous part)

All steps are in `sendSMSService.SendSMS`, `communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198`.

| # | Step | Lines | Outcome when it fails |
|---|---|---|---|
| 1 | Validate event: location, user, content, request ID, initiator ID present | `communications/cmd/communications/internal/usecases/sendsms/handler.go:L80-L101` | Error returned, message retried |
| 2 | Load location, require SMS feature enabled | `communications/cmd/communications/internal/usecases/sendsms/service.go:L262-L271` | Error, retried |
| 3 | Load `message_configs`, pick marketing or transactional service, require account SID, auth token and messaging service SID | `communications/cmd/communications/internal/usecases/sendsms/service.go:L273-L296` | Error, retried |
| 4 | Ask consent service for the SMS channel; use the marketing or transactional flag | `communications/cmd/communications/internal/usecases/sendsms/service.go:L237-L260` | Lookup error: retried. No consent: acknowledged, **nothing stored** (`communications/cmd/communications/internal/usecases/sendsms/handler.go:L126-L135`) |
| 5 | Load member from Core API; take the phone from `metadata.twilio.phone_number`; validate with libphonenumber against the location country | `communications/cmd/communications/internal/usecases/sendsms/service.go:L298-L348` | Lookup error: retried. Missing or invalid phone: transaction stored as `NO_PHONE`, acknowledged |
| 6 | Append a dictionary suffix: opt-out wording for marketing, standard-rates wording otherwise | `communications/cmd/communications/internal/repo/send_sms/repo.go:L71-L89` | Error, retried |
| 7 | Count segments of the final text; one credit per segment | `communications/cmd/communications/internal/usecases/sendsms/sms_segment_counter.go:L15-L22` | Error, retried |
| 8 | Compare with `message_credits.sms.balance` | `communications/cmd/communications/internal/usecases/sendsms/service.go:L360-L380` | Balance too low: stored as `NO_CREDIT`, acknowledged. No credits document: retried |
| 9 | Atomically decrement the balance if still sufficient | `communications/cmd/communications/internal/repo/send_sms/repo.go:L29-L42` | Error, retried |
| 10 | Write a `DEBIT` audit row | `communications/cmd/communications/internal/usecases/sendsms/service.go:L449-L465` | Error returned **after** the debit; retried, so credits can be debited again |
| 11 | Call Twilio `CreateMessage` with the messaging service SID and a status-callback URL | `communications/cmd/communications/internal/usecases/sendsms/service.go:L169-L177` | Refund credits, store `FAILED` transaction, write `REFUND` audit, return error; retried (`communications/cmd/communications/internal/usecases/sendsms/service.go:L540-L556`) |
| 12 | Store `SUBMITTED` transaction | `communications/cmd/communications/internal/usecases/sendsms/service.go:L482-L511` | Error returned **after** Twilio accepted the message; retried, so the SMS can be sent twice |
| 13 | Record an interaction on the lead timeline, best effort | `communications/cmd/communications/internal/usecases/sendsms/service.go:L224-L235` | Logged only |

The suffix lookup always requests language `en` (`communications/cmd/communications/internal/repo/send_sms/repo.go:L84`). No other localisation exists in the SMS path.

The status-callback URL is built from the public web host plus `/communications/v1/webhook-handlers/twilio/sms-status?requestId=…&locationId=…`: `communications/cmd/communications/internal/usecases/sendsms/service.go:L558-L567`.

### C.4 Delivery status

| # | Step | Evidence |
|---|---|---|
| 1 | Twilio posts to the status endpoint. `requestId` and `locationId` are required query parameters | `communications/cmd/communications/internal/usecases/webhook/handler.go:L215-L233` |
| 2 | Signature validated with the auth token of the location's active Twilio configuration | `communications/cmd/communications/internal/usecases/webhook/handler.go:L879-L891` |
| 3 | Raw callback stored as a message report | `communications/cmd/communications/internal/usecases/webhook/sms_callback/service.go:L39-L46` |
| 4 | If status is `delivered`: find the transaction by request ID, find members by phone and location, upsert the latest message for the conversation list | `communications/cmd/communications/internal/usecases/webhook/sms_callback/service.go:L48-L70` |

The transaction status itself is not updated by the callback. `message_transactions.status` stays `SUBMITTED`; the provider outcome lives in `message_reports`. Signature validation is skipped outside the `platform` environment: `communications/cmd/communications/internal/usecases/webhook/auth.go:L119-L129`.

### C.5 Inbound messages and keyword opt-out

| # | Step | Evidence |
|---|---|---|
| 1 | Each Twilio messaging service is created with an inbound URL containing the location ID | `communications/cmd/communications/internal/twilio/messaging_service.go:L16-L66` |
| 2 | Handler validates location and signature, reads `Body`, `From`, `To`, `MessageSid`, `MessagingServiceSid`, `NumSegments` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L285-L347` |
| 3 | Reject if this `MessageSid` was already stored | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L109-L113` |
| 4 | Find members by phone and location directly in the Core database. None found: discard with 200 | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L160-L173` |
| 5 | Keyword check on the upper-cased body: opt-out words and opt-in words | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L248-L258`, lists at `communications/cmd/communications/internal/model/sms.go:L22-L25` |
| 6 | Store the message per matching member; if a keyword matched, update consent through the Core API | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L180-L201` |
| 7 | Which consent purpose changes depends on which messaging service received the reply and on the location's consent schema | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/sms_consent.go:L69-L135` |
| 8 | Upsert latest message; reconcile unread count when the feature flag is on | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L260-L275` |

The SMS keyword match does not trim whitespace. A reply of `STOP ` with a trailing space is stored as a normal message. The WhatsApp equivalent does trim (`communications/cmd/communications/internal/usecases/webhook/inbound_whatsapp/service.go:L110-L120`).

A second inbound route exists for a shared short-code account. It resolves the corporate group from the Twilio account SID and searches that group's locations in one country: `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L132-L158` and `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L277-L292`.

### C.6 Conversations (two-way view)

A member's thread is assembled on request by merging outbound messages listed live from Twilio with inbound messages stored in MongoDB: `communications/cmd/communications/internal/usecases/conversations/service.go:L83-L135`. Routes: `communications/cmd/communications/internal/usecases/conversations/apihandler.go:L70-L82`.

## C′. End-to-end workflow: registration and provisioning

### Sender types found in code

| Sender type | Where | Evidence |
|---|---|---|
| Alphanumeric sender | Registration status webhook in `communications`; create and update in Desk | `communications/cmd/communications/internal/usecases/webhook/alpha_sender_registration/service.go:L45`, `gopkg/pkg/clients/sms/sms-updater.go:L62-L117` |
| Toll-free numbers (US and Canada) | Two numbers bought per location, one per messaging service; verification events tracked | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L445-L506` |
| A2P 10DLC ("mixed" configuration) | US and Canada only, and only for two named corporate groups | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L293-L308`, `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L160-L163` |
| Mobile numbers (Australia) | Purchased when the regulatory bundle is approved; alpha senders removed | `communications/cmd/communications/internal/usecases/webhook/sms_registration/service_au.go:L57-L250` |
| UK regulatory bundle | Status tracked | `communications/cmd/communications/internal/usecases/webhook/sms_registration/service_uk.go:L42` |
| Short codes (one corporate group, New Zealand) | Shared account copied into each location's configuration | `communications/cmd/communications/internal/repo/configuration/repo.go:L132-L163` |

Country rules are data, not code, in `communications`: the Desk database collection `sms_country_configurations` holds `phone_number`, `two_way_comms` and `validations` per country (`communications/cmd/communications/internal/model/sms_country_configs.go:L3-L12`). Desk has its own hardcoded country map with four categories (`gopkg/pkg/clients/sms/domain/sms-config.go:L36-L43`). The two sources were not reconciled in this analysis.

### Creating a location's SMS setup

`POST /communications-internal/v1/configuration/sms/locations/{locationId}`, API-key protected: `communications/cmd/communications/internal/usecases/messageconfiguration/handler.go:L54-L61`. Desk forwards to it: `gopkg/cmd/desk/usecases/communications/http.go:L58-L74`.

| # | Step | Evidence |
|---|---|---|
| 1 | Validate sender type; "mixed" needs US or Canada and an allowed corporate group | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L233-L247` |
| 2 | Refuse if an active sub-account with the same friendly name exists; otherwise create a sub-account under the main Twilio account | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L630-L647` |
| 3 | Create messaging services: transactional and marketing, or a single mixed one | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L649-L697` |
| 4 | Optionally create Notify services (feature flag) | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L320-L334` |
| 5 | US and Canada: buy two toll-free numbers and attach them; create an Event Streams sink and subscription for verification events | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L445-L478` |
| 6 | Mixed: create an Event Streams sink and subscription for A2P registration events | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L394-L411` |
| 7 | Persist `message_configs` (Core database) and `twilio_bundles` (Desk database) | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L545-L558` |

If a Twilio step fails part-way, the new sub-account is closed (`communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L689-L697`). If the final database writes fail, the error is posted to Slack and the call still returns success (`communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L551-L557`), leaving a live Twilio sub-account without a matching record.

Registration progress arrives through five webhook routes and updates `twilio_bundles`: `communications/cmd/communications/internal/usecases/webhook/handler.go:L111-L115`.

### What still lives in Desk (`gopkg`)

Desk exposes eighteen SMS routes of its own (`gopkg/cmd/desk/usecases/sms/http.go:L38-L110`) backed by its own Twilio client: address configuration, alpha sender, number purchase, regulatory bundles, toll-free verification (`gopkg/pkg/clients/sms/sms-setup.go:L84-L200`, `gopkg/pkg/clients/sms/sms_regulatory_compliance.go:L69-L324`). It reads the SMS balance and buys bundles through Horus (`gopkg/cmd/desk/usecases/sms/setup_sms.go:L57-L127`). This matches the transcript: registration is "more or less in the middle" of moving.

## C″. Credits and billing

| Concern | Finding | Evidence |
|---|---|---|
| Ledger | One balance per location in `message_credits.sms.balance` | `communications/cmd/communications/internal/model/message_credits.go:L5-L17` |
| Charge unit | SMS segments of the final text, per recipient | `communications/cmd/communications/internal/usecases/sendsms/service.go:L350-L356` |
| Debit and refund | Atomic conditional decrement; refund on provider failure | `communications/cmd/communications/internal/repo/send_sms/repo.go:L29-L56` |
| Audit trail | `message_credit_audits` rows of type `CREDIT`, `DEBIT`, `REFUND` with remaining balance and request ID | `communications/cmd/communications/internal/model/message_credit_audits.go:L7-L26` |
| Purchasing | Bundles priced per country; top-up requests stored; credits added. All in Horus | `horus/app/src/messages/services/messageService.ts:L50-L56`, `horus/app/src/messages/domain/messageCreditManager.ts:L13-L25` |
| Recurring allocation | `sms_credit_subscriptions` with `monthly_credits` in Desk | `gopkg/cmd/desk/domain/sms_credit_subscription.go:L16-L27` |
| Invoicing | Not found in the analysed repositories. Horus offers a CSV download of top-ups | `horus/app/src/messages/services/messageService.ts:L26-L30` |
| Refund on non-delivery | Not found in `communications`: credits are refunded only when the Twilio API call itself fails, not when Twilio later reports the message undelivered. The older Horus path has a route on which a caller holding an API key reports a failed message; Horus then marks the transaction failed and refunds its credits. The caller is the Twilio runtime of `notifier-pusher`, when its Twilio call fails (`glofox/packages/notifier-pusher/src/Infra/Http/HorusMessageFailureHttpClient.ts:L14-L32`) | `communications/cmd/communications/internal/usecases/sendsms/service.go:L200-L220`, `horus/app/src/messages/routes/apiKeyAuthenticated/v1/messages.ts:L13-L21`, `horus/app/src/messages/services/messageReportsService.ts:L16-L21` |

How the monthly allocation in `sms_credit_subscriptions` is applied to the balance was not traced; no scheduler for it was found in Desk's SMS use cases.

## D. Sequence diagrams

### D.1 Staff sends a marketing SMS

```mermaid
sequenceDiagram
    autonumber
    participant D as Dashboard
    participant A as communications API
    participant S as SNS commands topic
    participant Q as SQS send-sms queue
    participant W as communications consumer
    participant C as Core API
    participant M as MongoDB
    participant T as Twilio
    D->>A: POST /communications/v1/sms/send
    A->>S: SendSMSV1 per user
    A-->>D: 200 queued
    S->>Q: filtered on event SendSMSV1
    Q->>W: deliver
    W->>C: GET location
    W->>M: read message_configs
    W->>C: GET member, with retry
    W->>M: read user_consents and location schema
    alt no marketing consent
        W-->>Q: acknowledge, nothing stored
    else consent present
        W->>C: GET member phone
        W->>C: GET dictionary suffix
        W->>M: conditional decrement message_credits
        W->>M: insert DEBIT audit
        W->>T: CreateMessage with StatusCallback
        alt Twilio accepts
            W->>M: insert message_transactions SUBMITTED
            W->>C: POST interaction, best effort
            W-->>Q: acknowledge
        else Twilio rejects
            W->>M: refund, FAILED transaction, REFUND audit
            W-->>Q: error, message becomes visible again
        end
    end
```

### D.2 Delivery receipt

```mermaid
sequenceDiagram
    participant T as Twilio
    participant H as communications webhook handler
    participant M as MongoDB
    T->>H: POST sms-status with requestId and locationId
    H->>M: read message_configs for auth token
    H->>H: validate X-Twilio-Signature
    H->>M: insert message_reports
    opt status is delivered
        H->>M: find message_transactions by request_id
        H->>M: find users by phone and location
        H->>M: upsert sms_latest_messages
    end
    H-->>T: 200
```

### D.3 Member replies STOP

```mermaid
sequenceDiagram
    participant U as Member phone
    participant T as Twilio
    participant H as communications webhook handler
    participant M as MongoDB
    participant C as Core API
    U->>T: STOP
    T->>H: POST locationId sms-inbound
    H->>H: validate signature
    H->>M: MessageSid already stored?
    H->>M: find users by phone and location
    H->>M: insert sms_inbound_messages
    H->>M: read message_configs and consent schema
    H->>C: PATCH member consent for the SMS purpose
    Note over C: Core API then synchronises with the consent service, see document 07
    H->>M: upsert sms_latest_messages
    H-->>T: 200
```

### D.4 Provisioning a US location

```mermaid
sequenceDiagram
    participant K as Desk
    participant A as communications internal API
    participant T as Twilio
    participant M as MongoDB
    K->>A: POST configuration sms locations id
    A->>T: list sub-accounts by friendly name
    A->>T: create sub-account
    A->>T: create transactional messaging service
    A->>T: create marketing messaging service
    A->>T: search and buy two toll-free numbers
    A->>T: attach numbers to services
    A->>T: create Event Streams sink and subscription
    A->>M: insert message_configs
    A->>M: insert twilio_bundles
    A-->>K: 200
    T-->>A: later, toll-free verification events
    A->>M: update twilio_bundles status
```

### D.5 Legacy Horus path (boundary unknown)

*Rewritten on 18 December 2026. The heading keeps its old name so that links still work; the boundary is no longer unknown.*

```mermaid
sequenceDiagram
    participant D as Client
    participant H as horus
    participant C as communications internal API
    participant M as MongoDB
    participant S as SNS events topic
    participant X as notifier-pusher
    participant TN as Twilio Notify
    D->>H: POST branches id messages
    H->>M: select users with a valid phone
    H->>C: POST users consent-status retrieve, channel sms
    C-->>H: user ids with consent
    H->>M: consume credits
    H->>S: SMS_TRIGGERED with phone list and body
    H->>M: insert message_transactions
    S-->>X: triage, then the Twilio runtime
    X->>C: GET SMS configuration of the location
    C-->>X: account, auth token, Notify service
    X->>TN: one notification for all phone numbers
    TN-->>H: status callbacks
    X-->>H: POST messages failure, only if the Twilio call failed
```

Horus filters recipients by SMS consent through the `communications` bulk consent-status route before it publishes (`horus/app/src/messages/types/messageableUserFilter.ts:L67-L87`). The event then carries phone numbers and the text (`glofox/packages/domain-events/src/event/SMSTriggeredEventPayloadInterface.ts:L3-L12`).

`notifier-pusher` consumes it in two steps. A triage runtime re-publishes the event with a label; the Twilio runtime reads the labelled copy, asks `communications` for the location's Twilio credentials, and creates one Twilio Notify notification for all recipients, with a status callback that points back at Horus (`glofox/packages/notifier-pusher/src/Domain/Task/TriageIntegrationForwarder.ts:L40-L57`, `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L40-L72`). The sender checks no consent of its own. If the Twilio call fails it reports the failure to Horus, which refunds the credits (`glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L78-L84`).

The path is deployed in production with two containers for the Twilio runtime, and the Horus routes are in the production route table (`glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L5-L6`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L345-L439`). Whether it still carries traffic is not in code; see [17 §2](17-unknowns-and-gaps.md). A side-by-side comparison of the two SMS paths is in [26](26-notifier-pusher-and-horus-sms.md), section D.1.

## E. Implementation walkthrough

### Business rules worth knowing

- Marketing and transactional messages use different Twilio messaging services inside the same sub-account (`communications/cmd/communications/internal/model/configuration.go:L19-L28`).
- Without a location consent schema, transactional SMS is always allowed, unless the location uses a "mixed" messaging service, in which case transactional follows marketing consent (`communications/cmd/communications/internal/usecases/consent/consent_status_resolver.go:L126-L143`).
- A terminal business outcome (`NO_PHONE`, `NO_CREDIT`, no consent) acknowledges the queue message. A technical failure returns an error and the message is retried (`communications/cmd/communications/internal/usecases/sendsms/handler.go:L48-L59`).
- The recipient number is never taken from the command. It is the Twilio-formatted number stored on the member.

### Dependency injection

Everything is constructed by hand in `main`. The SMS wiring is at `communications/cmd/communications/main.go:L501-L524`; the Twilio client and configuration service at `communications/cmd/communications/main.go:L207-L231`.

### Recommended reading order

| Step | File | Function | Purpose | Input → Output | Next |
|---|---|---|---|---|---|
| 1 | `communications/cmd/communications/internal/usecases/sendsms/apihandler.go:L56-L85` | `SendSms` | HTTP entry | JSON → `SendSmsRequest` | 2 |
| 2 | `communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L47-L73` | `processPublishing` | Fan out | request → N commands | 3 |
| 3 | `communications/cmd/communications/internal/queue/smsconsumer.go:L50-L82` | `consume` | Queue polling | SQS message → event | 4 |
| 4 | `communications/cmd/communications/internal/usecases/sendsms/handler.go:L37-L66` | `Handle` | Outcome mapping | event → ack or error | 5 |
| 5 | `communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198` | `SendSMS` | The algorithm | event → `SendSMSResult` | 6, 7, 8 |
| 6 | `communications/cmd/communications/internal/repo/configuration/repo.go:L51-L87` | `GetMessageConfigs` | Tenant Twilio config | location ID → config | back to 5 |
| 7 | `communications/cmd/communications/internal/usecases/consent/consent_status_resolver.go:L104-L166` | `ResolveSMS` | Consent decision | merged consent → two flags | back to 5 |
| 8 | `communications/cmd/communications/internal/twilio/sms.go:L58-L74` | `Send` | Provider call | SMS → message SID | 9 |
| 9 | `communications/cmd/communications/internal/usecases/webhook/handler.go:L215-L270` | `HandleTwilioSMSStatusCallBack` | Receipt | form post → report | 10 |
| 10 | `communications/cmd/communications/internal/usecases/webhook/inbound_sms/service.go:L109-L130` | `ProcessInboundSMS` | Replies | form post → stored message, consent change | 11 |
| 11 | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L233-L365` | `CreateMessageConfigs` | Provisioning | location → Twilio resources | end |

## Limitations visible in code

| Limitation | Evidence |
|---|---|
| No deduplication on redelivery in `communications`; two failure points after money or message has moved. Sends requested by `automations` have a guard upstream, see [23](23-automations-send-decisions.md) | `communications/cmd/communications/internal/usecases/sendsms/service.go:L164-L194` |
| No rate limiting or throttling. No scheduling in the `communications` send path; delays and scheduled campaign messages are decided in `automations` | Not found by a search of the first five repositories. The gateways in front of the send API have one default throttle and nothing per tenant: [25](25-gateway-routing-and-exposure.md). See also [23](23-automations-send-decisions.md) |
| Quiet hours only for event-driven automations | `communications` has none. `automations` can hold an instant event trigger outside 09:00 to 20:00 location time. Staff sends, campaigns and scheduled triggers are not covered: `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L237-L260` |
| Suffix text only requested in English | `communications/cmd/communications/internal/repo/send_sms/repo.go:L84` |
| No-consent outcomes leave no record | `communications/cmd/communications/internal/usecases/sendsms/handler.go:L126-L135` |
| Outbound conversation history depends on a live Twilio call | `communications/cmd/communications/internal/usecases/conversations/service.go:L106-L135` |
| Twilio credentials per location stored in the application database | `communications/cmd/communications/internal/repo/configuration/repo.go:L56-L76` |
| Hardcoded Twilio identifiers for one shared account | `communications/cmd/communications/internal/repo/configuration/repo.go:L24-L30` (values not reproduced) |
| Two parallel provisioning implementations | `communications` and `gopkg/pkg/clients/sms` |
| Two parallel send implementations on two Twilio products. The older one uses Twilio Notify, for which Twilio has announced an end date (external source, see [26](26-notifier-pusher-and-horus-sms.md), section D.3) | `communications/cmd/communications/internal/twilio/sms.go:L58-L74`, `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L66-L72` |
| A failing command is tried twice, two minutes apart, then parked in a dead-letter queue. Nothing replays it | `gf-app-infra/modules.tf:L2299-L2310`, `gf-app-infra/modules/sqs/variables.tf:L47-L51` |

## IPS Part C answers for SMS

| Question | Answer from code |
|---|---|
| Sender type per region | Alpha sender, toll-free (US, CA), A2P 10DLC (US, CA, two corporate groups), mobile numbers (AU), regulatory bundle (UK), short code (one group in NZ). Per-country flags are data in `sms_country_configurations`; values not visible. |
| One-way or two-way by region | Controlled by `two_way_comms` per country (data). Inbound handling exists for every location that has a messaging service. |
| Registration flow and who runs it | Support staff through Desk. Status flows back through Twilio webhooks and Slack alerts. The transcript adds that staff complete forms in the Twilio console; that step is outside code. |
| Account per location | Yes, one Twilio sub-account per location, except one shared short-code account. |
| Delivery receipts and inbound handling | Both implemented, see C.4 and C.5. |
