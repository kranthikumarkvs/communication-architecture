# 06 — WhatsApp deep dive

Confidence for this document: CONFIRMED for everything inside `communications` and `automations`.

**Update of 18 December 2026.** The first version of this document ended at the call to GymSales, because the GymSales source was not available. A clone of that repository has now been read for the WhatsApp path only, and [28](28-gymsales-side-of-whatsapp.md) describes it. The statements below that depended on it are corrected and marked "GymSales". References that start with `gymsales/` are relative to that separate clone.

## A. Functional overview

**What it does.** Lets staff and automations send WhatsApp messages to members, either free text or an approved template, shows two-way conversations in the dashboard, applies a monthly message allowance per location, and updates WhatsApp consent when a member replies with a keyword.

**The most important fact.** Glofox does not talk to Meta or to Twilio for WhatsApp. Every WhatsApp operation is an HTTP call to **GymSales**, a separate system reached at a configured host with a bearer API key (`communications/cmd/communications/internal/gymsales/client.go:L22-L28`, `communications/cmd/communications/config/config.yaml:L108-L112`). Number onboarding, template approval, the WhatsApp Business provider, the 24-hour session rule and message storage all sit behind that boundary.

**What sits behind the boundary (GymSales).** GymSales sends through **Twilio**, with one Twilio sub-account per WhatsApp number. It enforces the 24-hour session rule, stores the message text, and sends its own consent notice before the first message to a new recipient (`gymsales/app/workers/external_whatsapp_sender_worker.rb:L75-L96`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L115-L141`, `gymsales/app/models/external_whatsapp.rb:L83-L86`, `gymsales/app/models/external_whatsapp.rb:L135-L172`). So for WhatsApp the chain is Glofox, then GymSales, then Twilio, then the WhatsApp network.

**Who initiates a send.**

| Initiator | Entry point | Content | Evidence |
|---|---|---|---|
| Staff in the dashboard | `POST /communications/v1/whatsapp/send` | Free text or template ID | `communications/cmd/communications/internal/usecases/whatsapp/send/apihandler.go:L82-L88` |
| Automation workflow or campaign | `SEND_WHATSAPP` command | Template ID only | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/whatsapp/WhatsAppActionExecutor.java:L94-L124`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/whatsapp/WhatsAppActionExecutor.java:L152-L166` |

**When WhatsApp is available for a location.** Three conditions, all checked in code:

1. The location's consent schema contains a WhatsApp channel (`communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L320-L340`).
2. The schema returned to clients only keeps the WhatsApp channel when a feature flag is on and GymSales reports the location as enabled (`communications/cmd/communications/internal/usecases/consent/location_consent_service.go:L302-L319`).
3. A message allowance resolves to more than zero, or overage is set to unlimited (`communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L465-L491`).

## B. Technical architecture

| Component | Role | Evidence |
|---|---|---|
| Send API handler | Staff entry point; also `GET /whatsapp/status` | `communications/cmd/communications/internal/usecases/whatsapp/send/apihandler.go:L23-L24`, `communications/cmd/communications/internal/usecases/whatsapp/send/apihandler.go:L82-L88` |
| Processing service | Publishes one `SEND_WHATSAPP` per recipient | `communications/cmd/communications/internal/usecases/whatsapp/send/processing/service.go:L41-L59` |
| WhatsApp consumer | Reads `communications-send-whatsapp-<env>` | `communications/cmd/communications/internal/queue/whatsappconsumer.go:L40` |
| WhatsApp service | Eligibility, content, allowance, dispatch | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L235-L255` |
| GymSales client | Templates, status, outbound messages, conversations | `communications/cmd/communications/internal/gymsales/client.go:L22-L28` |
| Allowance service | Resolves included messages by location, corporation or default | `communications/cmd/communications/internal/usecases/whatsapp/allowance/service.go:L54-L74`, `communications/cmd/communications/internal/usecases/whatsapp/allowance/service.go:L112-L117` |
| Usage counters repository | Atomic reserve and release of a monthly slot | `communications/cmd/communications/internal/repo/message_usage_counters/repo.go:L36-L81` |
| Usage and overage APIs | Show usage; switch overage mode | `communications/cmd/communications/internal/usecases/whatsapp/usage/apihandler.go:L17-L55`, `communications/cmd/communications/internal/usecases/whatsapp/overage/apihandler.go:L16-L46` |
| Conversations API | Proxies GymSales conversation data, enriched with member profiles | `communications/cmd/communications/internal/usecases/whatsapp/conversations/apihandler.go:L57-L66` |
| Templates API | Proxies the GymSales template list | `communications/cmd/communications/internal/usecases/gymsales_templates/apihandler.go:L49-L52` |
| Inbound webhook | Receives member replies from GymSales, HMAC-verified | `communications/cmd/communications/internal/usecases/webhook/handler.go:L377-L408` |

```mermaid
flowchart TB
    DASH["Dashboard staff"]
    AUTO["automations"]
    subgraph communications
        API["whatsapp send API"]
        PROC["processing service"]
        CONS["whatsapp consumer"]
        SVC["WhatsApp service"]
        ALLOW["allowance and usage"]
        CONV["conversations API"]
        TPL["templates API"]
        WH["inbound webhook<br/>HMAC middleware"]
        CONSENT["consent service"]
    end
    TOPIC(["SNS commands topic"])
    Q[["communications-send-whatsapp queue"]]
    CORE["Core API"]
    MDB[("Communications DB<br/>allowances, counters, overage")]
    GS["GymSales API"]
    META["Twilio<br/>called by GymSales"]

    DASH --> API --> PROC --> TOPIC
    AUTO --> TOPIC
    TOPIC --> Q --> CONS --> SVC
    SVC --> CONSENT
    SVC --> CORE
    SVC --> ALLOW --> MDB
    SVC --> GS
    DASH --> CONV --> GS
    DASH --> TPL --> GS
    GS --> META
    GS -. "inbound message" .-> WH --> CORE
```

## C. End-to-end workflow

### C.1 Accepting a staff send

The API publishes one `SEND_WHATSAPP` command per user and reports accepted and failed counts (`communications/cmd/communications/internal/usecases/whatsapp/send/processing/service.go:L41-L59`). Nothing is sent synchronously.

### C.2 Processing a command

`WhatsAppService.SendWhatsApp`, `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L235-L255`. A "soft skip" means the message is acknowledged and nothing is sent.

| # | Step | Evidence | Outcome when the check fails |
|---|---|---|---|
| 1 | Load the location | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L320-L328` | Lookup error: retried. Missing: soft skip |
| 2 | Location consent schema must contain WhatsApp | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L330-L337` | Soft skip |
| 3 | Load the member; must exist, be active and have a phone number | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L342-L373` | Soft skip |
| 4 | Consent from the consent service: marketing or transactional status of the WhatsApp channel, by `is_marketing` | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L673-L692` | Soft skip |
| 5 | Build content. Free text when `content` is set; otherwise fetch the template from GymSales and fill its variables | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L375-L421` | Unknown token: error |
| 6 | Reserve a slot in this month's usage counter | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L465-L491` | Limit reached or no allowance: soft skip |
| 7 | POST the outbound message to GymSales | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L423-L449` | See step 8 |
| 8 | Interpret the result | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L591-L637` | Stored: sent. No response or 5xx: release slot, error, retried. 4xx: release slot, soft skip |
| 9 | Record an interaction (best effort) | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L260-L275` | Logged only |

### C.3 Templates and variables

- Templates are owned by GymSales. Glofox lists them (`GET /api/v1/templates`) and fetches one by ID at send time: `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L694-L707`.
- A template body may contain tokens in square brackets. Only three are accepted: member first name, branch name and branch email (`communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L756-L763`). Values are sent to GymSales as ordered variables.
- Template creation, submission and approval: not found in the Glofox repositories. In GymSales a template counts as approved when an administrator has ticked an approval flag and entered the provider's content identifier; no code asks Twilio for the approval status, and a template without the identifier fails at send time (`gymsales/app/controllers/admin/templates_controller.rb:L29`, `gymsales/app/controllers/templates_controller.rb:L149`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L75-L96`). See [28](28-gymsales-side-of-whatsapp.md), section E.

### C.4 Allowance, usage and overage

| Concept | Behaviour | Evidence |
|---|---|---|
| Allowance | Included messages per month. The most specific record wins: location, then corporation, then default | `communications/cmd/communications/internal/usecases/whatsapp/allowance/service.go:L112-L117`, `communications/cmd/communications/internal/model/message_allowance.go:L8-L27` |
| Period | Calendar month starting at local midnight in the location's time zone | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L213-L217` |
| Counter | One document per location and period; reservation is an atomic conditional increment | `communications/cmd/communications/internal/repo/message_usage_counters/repo.go:L62-L81`, `communications/cmd/communications/internal/model/message_usage_counters.go:L5-L16` |
| Overage mode | `off` stops at the allowance. `unlimited` keeps counting with no cap | `communications/cmd/communications/internal/model/message_overage_settings.go:L8-L23`, `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L539-L573` |
| Changing overage | `PUT /communications/v1/message-usage/whatsapp/overage` | `communications/cmd/communications/internal/usecases/whatsapp/overage/apihandler.go:L16-L46` |
| Viewing usage | `GET /communications/v1/whatsapp/usage` | `communications/cmd/communications/internal/usecases/whatsapp/usage/apihandler.go:L17-L55` |

The allowances repository only reads (`communications/cmd/communications/internal/repo/message_allowances/repo.go:L29-L39`). No code in these repositories creates or changes an allowance record, and nothing prices or bills overage. How allowances are provisioned is unknown.

### C.5 Conversations and the messaging window

Conversation lists and message history are fetched live from GymSales and joined with member profiles from Core API (`communications/cmd/communications/internal/usecases/whatsapp/conversations/service.go:L79-L116`). Glofox stores no WhatsApp message bodies. GymSales stores them in its own table, and no clean-up job for that table was found (`gymsales/db/schema.rb:L984-L1006`; [28](28-gymsales-side-of-whatsapp.md), section G).

`GET …/users/{user_id}/messaging-window` returns the time of the newest inbound message so the dashboard can show whether a free-text reply is still allowed (`communications/cmd/communications/internal/usecases/whatsapp/conversations/service.go:L114-L122`). The Glofox send path does **not** enforce a session window itself. GymSales does: a free-text message is rejected with HTTP 422 unless the recipient wrote to that location in the last 24 hours, and templates are exempt (`gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L114-L128`, `gymsales/app/models/external_whatsapp.rb:L83-L86`). The Glofox send path treats that answer as a soft skip and gives the allowance slot back (`communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L591-L603`). The staff user is not told that the message was not sent.

### C.6 Inbound messages and consent keywords

| # | Step | Evidence |
|---|---|---|
| 1 | GymSales posts to `/communications/v1/webhook-handlers/gymsales/whatsapp-inbound` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L116` |
| 2 | Middleware verifies an HMAC-SHA256 signature over the body with a timestamp, using a shared secret and a freshness window (one hour by default) | `communications/pkg/http/middleware/hmac.go:L15-L70`, `communications/cmd/gk/middleware.go:L121-L128` |
| 3 | The body is trimmed and upper-cased. If it is not an opt-in or opt-out keyword, the request is accepted and nothing else happens | `communications/cmd/communications/internal/usecases/webhook/inbound_whatsapp/service.go:L57-L61`, `communications/cmd/communications/internal/usecases/webhook/inbound_whatsapp/service.go:L110-L120` |
| 4 | The member is loaded, must be active and must belong to the location | `communications/cmd/communications/internal/usecases/webhook/inbound_whatsapp/service.go:L82-L106` |
| 5 | Every WhatsApp purpose in the location's schema is set to the new value through the Core API consent endpoint | `communications/cmd/communications/internal/usecases/webhook/inbound_whatsapp/service.go:L122-L148` |

Inbound message content is not stored by Glofox. GymSales stores it and passes every text reply on; it does not interpret keywords itself (`gymsales/app/workers/external_incoming_whatsapp_worker.rb:L33-L42`). The consent notice that GymSales sends on first contact tells the recipient to reply STOP, so that notice and the keyword handling in the table above are two halves of one opt-out mechanism that live in two products.

## D. Sequence diagrams

### D.1 Outbound template message from an automation

```mermaid
sequenceDiagram
    autonumber
    participant A as automations
    participant C as communications API
    participant S as SNS commands topic
    participant W as communications consumer
    participant K as Core API
    participant M as Communications DB
    participant G as GymSales
    A->>C: GET consent-status
    A->>S: SEND_WHATSAPP with template_id
    S->>W: via communications-send-whatsapp queue
    W->>K: GET location
    W->>W: schema has WhatsApp?
    W->>K: GET member
    W->>W: active, phone, consent?
    W->>G: GET template by id
    W->>W: fill variables
    W->>M: reserve monthly slot
    alt slot held
        W->>G: POST outbound-messages with Idempotency-Key
        alt stored
            W->>K: POST interaction
        else 5xx or no response
            W->>M: release slot
            W-->>S: error, message retried
        else 4xx
            W->>M: release slot
        end
    else limit reached
        W->>W: soft skip
    end
```

### D.2 Inbound keyword

```mermaid
sequenceDiagram
    participant U as Member
    participant G as GymSales
    participant H as communications webhook
    participant K as Core API
    U->>G: WhatsApp reply
    G->>H: POST whatsapp-inbound, signed
    H->>H: verify HMAC and timestamp
    H->>H: keyword?
    opt opt-in or opt-out keyword
        H->>K: GET member
        H->>K: PATCH member consent, WhatsApp purposes
    end
    H-->>G: 200
```

## E. Implementation walkthrough

### Request to GymSales

The outbound request carries: message type (text or template), channel WhatsApp, sender reference = location ID, recipient = E.164 phone plus user ID as reference, content, and four context-data keys as metadata (`communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L423-L449`, `communications/cmd/communications/internal/gymsales/models.go:L42-L50`).

### Retries and idempotency

The client retries a 5xx up to three times with a 200 ms linear back-off, reusing one `Idempotency-Key` for those attempts (`communications/cmd/communications/internal/gymsales/client.go:L116-L146`). The key is a fresh UUID for each call to the function, so a queue redelivery of the same command uses a **different** key. A message that GymSales accepted but whose handler then failed can be sent twice.

GymSales does not read the key at all: a keyword search of its application code, route file and schema finds only an unused error helper (`gymsales/app/controllers/concerns/external_api_error_handler.rb:L50-L52`). The three client retries are therefore not protected either. A retry after a 5xx or a timeout on a request that GymSales had in fact stored creates a second message. This was read from the code and not tested.

### Status caching

GymSales enablement per location is cached in process (`communications/cmd/communications/init.go:L327-L334`). `limit_reached` is recalculated on every status call (`communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L147-L162`).

### Recommended reading order

| Step | File | Function | Purpose | Next |
|---|---|---|---|---|
| 1 | `communications/cmd/communications/internal/usecases/whatsapp/send/apihandler.go:L82-L88` | route registration | HTTP entry | 2 |
| 2 | `communications/cmd/communications/internal/usecases/whatsapp/send/processing/service.go:L41-L59` | `Process` | Fan-out | 3 |
| 3 | `communications/cmd/communications/internal/queue/whatsappconsumer.go:L40` | `ConsumeSendWhatsapp` | Queue entry | 4 |
| 4 | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L235-L255` | `SendWhatsApp` | Orchestration | 5 |
| 5 | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L320-L373` | `resolveEnabledLocation`, `resolveEligibleMember` | Eligibility | 6 |
| 6 | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L375-L421` | `buildContent`, `buildTemplateContent` | Content | 7 |
| 7 | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L465-L515` | `reserveSend`, `resolveLimit` | Allowance | 8 |
| 8 | `communications/cmd/communications/internal/gymsales/client.go:L116-L146` | `PostOutboundMessage` | Provider call | 9 |
| 9 | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L591-L637` | `finishSend`, `gymSalesSendOutcome` | Result handling | 10 |
| 10 | `communications/cmd/communications/internal/usecases/webhook/inbound_whatsapp/service.go:L57-L80` | `ProcessInboundWhatsApp` | Inbound | end |

## Limitations visible in code

| Limitation | Evidence |
|---|---|
| No delivery or read status in Glofox. The only outcome known to Glofox is whether GymSales stored the message. GymSales records delivery and read status and can forward it, behind a per-company switch, but `communications` has no receiving route at the analysed commit | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L622-L637`, `gymsales/app/services/glofox_whatsapp_status_forwarder.rb:L27-L39`; [28](28-gymsales-side-of-whatsapp.md), section F |
| No outbound message record in a Glofox database | Not found. Only an interaction and a usage count are written |
| Session window enforced by GymSales, not by Glofox. A rejected free-text message is a silent skip on the Glofox side | `communications/cmd/communications/internal/usecases/whatsapp/conversations/service.go:L114-L122`, `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L114-L128` |
| Duplicate send possible on redelivery and on client retry; GymSales ignores the idempotency key | `communications/cmd/communications/internal/gymsales/client.go:L116-L146`, `gymsales/app/controllers/concerns/external_api_error_handler.rb:L50-L52` |
| GymSales sends its own consent notice before the first message to a new recipient. Glofox neither requests nor records it, and GymSales' count of billable messages includes it | `gymsales/app/models/external_whatsapp.rb:L126-L130`, `gymsales/app/queries/outbound_whatsapp_usage.rb:L26-L40` |
| A failure inside GymSales after it answered "accepted" (no number, a provider rejection, a failed consent notice) does not reach Glofox at the analysed commits: the status forward has no receiving route, and the Glofox client never asks for a message's status. The allowance slot stays used | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L143-L167`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L169-L182`; [28](28-gymsales-side-of-whatsapp.md), sections D.1 and F |
| 4xx from GymSales is dropped silently; the staff user is not told | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L591-L604` |
| Three template variables only | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L756-L763` |
| Allowance provisioning and overage billing | Not found in the analysed repositories |
| Media, attachments, interactive messages | Not found in the analysed repositories |

## IPS Part C answers for WhatsApp

| Question | Answer from code |
|---|---|
| Direct to Meta or through a provider | Through a provider, one step removed. Glofox calls the GymSales HTTP API; GymSales sends through Twilio with one sub-account per WhatsApp number. See [28](28-gymsales-side-of-whatsapp.md), section C. |
| Template approval flow | Held in GymSales as a manual approval flag plus the provider's content identifier. No code reads the approval status from the provider. Glofox only reads the template list. |
| Session window rules | Displayed to staff by Glofox; enforced by GymSales for free text (24 hours since the recipient's last inbound message). Templates are exempt. |
| Customer adoption and feedback | Not derivable from source. |
| Credit or limit rules | Monthly included-message allowance per location, corporation or default; overage mode `off` or `unlimited`; atomic usage counter. No pricing or billing code. |
