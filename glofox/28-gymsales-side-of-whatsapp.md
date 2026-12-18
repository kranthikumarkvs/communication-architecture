# 28 — GymSales side of WhatsApp

*Added on 18 December 2026 from a clone of the `gymsales` repository, which belongs to a different product and was not part of the first analysis.*

Confidence for this document: CONFIRMED for what the GymSales code contains at the analysed commit. Only the part of GymSales that the Glofox WhatsApp path touches was read. The rest of that product is out of scope.

**How to read the references.** Paths that start with `gymsales/` are relative to the separate `gymsales` clone, not to the `glofoxinc/` folder. The repository holds files with secrets; none was opened.

## A. What this document settles

[06](06-whatsapp-deep-dive.md) could describe WhatsApp only up to an HTTP call to GymSales. Gap §5 in [17](17-unknowns-and-gaps.md) listed what was unknown behind that call. Most of it is now answered.

| Question from gap §5 | Answer | Section |
|---|---|---|
| Which WhatsApp provider does GymSales use? | **Twilio**, with one Twilio sub-account per WhatsApp number | C |
| How is a template approved? | An administrator ticks a box in GymSales and enters the provider's content identifier. No code asks Twilio for the approval status | E |
| Is the 24-hour session rule enforced? | **Yes, in GymSales.** A free-text message is rejected unless the recipient wrote to that location in the last 24 hours | D |
| Where is message history stored, and for how long? | In a GymSales table, with the message text. No clean-up job was found | G |
| Are there delivery and read receipts? | GymSales records them. Sending them on to Glofox is behind a per-company switch, and no receiving route exists in `communications` at the analysed commit | F |
| How is a location's number onboarded? | In GymSales: a company gets a WhatsApp number, a switch, and a link to the Glofox location identifier | C |
| Cost per message | Not in code. GymSales exposes a count of billable messages | H |

One behaviour was not visible from Glofox at all: **GymSales sends its own consent notice before the first message to a new recipient.** Section D.

## B. The interface between the two systems

Glofox calls GymSales on a small partner API. GymSales calls Glofox for inbound messages and, behind a switch, for statuses.

| Direction | Call | Glofox side | GymSales side |
|---|---|---|---|
| Glofox to GymSales | Is WhatsApp enabled for this location? | `communications/cmd/communications/internal/gymsales/client.go:L282-L302` | `gymsales/app/controllers/api/v1/whatsapp_status_controller.rb:L10-L24` |
| Glofox to GymSales | List templates, get one template | `communications/cmd/communications/internal/gymsales/client.go:L57-L83` | `gymsales/app/controllers/api/v1/templates_controller.rb:L25-L93` |
| Glofox to GymSales | Send a message | `communications/cmd/communications/internal/gymsales/client.go:L119-L160` | `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L23-L74` |
| Glofox to GymSales | List conversations, read one, unread status, mark read | `communications/cmd/communications/internal/gymsales/client.go:L207-L262` | `gymsales/app/controllers/api/v1/conversations/history_controller.rb:L20-L49`, `gymsales/app/controllers/api/v1/conversations/messages_controller.rb:L14-L26` |
| GymSales to Glofox | A member replied | `communications/cmd/communications/internal/usecases/webhook/handler.go:L377-L408` | `gymsales/app/workers/glofox_inbound_message_worker.rb:L31-L54` |
| GymSales to Glofox | A message changed status | **No route found** | `gymsales/app/workers/glofox_whatsapp_status_worker.rb:L25-L49` |

GymSales also offers a status lookup for one message and a usage count (`gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L14-L21`, `gymsales/app/controllers/api/v1/message_usage_controller.rb:L10-L37`). The Glofox client has no method that calls either one (function list of `communications/cmd/communications/internal/gymsales/client.go`; the only outbound-message method is the send).

| Rule | Evidence |
|---|---|
| The partner API is declared as "External partner API (Glofox)" in the route file | `gymsales/config/routes.rb:L182-L193`, `gymsales/config/routes.rb:L280-L284` |
| Authentication: a bearer token that must belong to an active external partner | `gymsales/app/controllers/concerns/bearer_token_authentication.rb:L10-L33` |
| Calls from GymSales to Glofox are signed: HMAC-SHA256 over the timestamp and the body | `gymsales/app/lib/integrations/glofox/request_signature.rb:L7-L9`, `gymsales/app/lib/integrations/glofox/inbound_messages_client.rb:L22-L36` |
| A Glofox location is found through a GymSales "system integration" record that holds the Glofox location identifier | `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L30-L38` |

## C. Provider, numbers and enablement

| Fact | Evidence |
|---|---|
| Messages are sent with the Twilio client, from and to `whatsapp:` addresses | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L65-L73`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L95-L96` |
| The sending number is the company's own WhatsApp number, or a default number for the company's country | `gymsales/app/services/message_sender/whatsapp.rb:L20-L28` |
| The number must have a Twilio sub-account. Without one the message fails with a configuration error | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L115-L141` |
| "Enabled" means: a company switch is on and a WhatsApp number is assigned | `gymsales/app/models/company.rb:L614-L616` |
| A number is bought from a GymSales company screen, which requires a Twilio sub-account | `gymsales/app/controllers/companies_controller.rb:L156-L165` |

So the statement in [06](06-whatsapp-deep-dive.md) that Glofox does not talk to Twilio for WhatsApp stays true, and the provider behind GymSales is Twilio as well. The Twilio sub-account used here belongs to the GymSales number. It is not the sub-account that `communications` creates per location for SMS.

## D. What happens to one outbound message

```mermaid
sequenceDiagram
    autonumber
    participant C as communications
    participant API as GymSales partner API
    participant W as GymSales sender worker
    participant TW as Twilio
    participant R as Recipient
    C->>API: Send to phone P for location L, template or text
    API->>API: Find company for L. Check phone format
    alt Template
        API->>API: Template must exist, be marked approved, belong to the company
    else Free text
        API->>API: Recipient must have written in the last 24 hours
    end
    API-->>C: Accepted, with a message identifier
    opt First message from this company to P
        W->>TW: Consent notice from a template
        TW-)R: Notice: reply STOP to unsubscribe
    end
    W->>TW: The requested message
    TW-)R: Message
    TW-)API: Status callbacks
```

| # | Step | Evidence |
|---|---|---|
| 1 | Only the WhatsApp channel is accepted. The phone must be in international format | `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L24-L46` |
| 2 | Template: must exist as a WhatsApp template, be marked approved, and be available to the company. The text is rendered from the pattern and the variables | `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L93-L112` |
| 3 | Free text: plain format only, and **rejected when the recipient is outside the messaging window**, with an HTTP 422 answer | `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L114-L128`, `gymsales/app/controllers/concerns/external_api_error_handler.rb:L62-L64` |
| 4 | The window: an inbound message from that phone to that company in the last 24 hours | `gymsales/app/models/external_whatsapp.rb:L83-L86` |
| 5 | A record is stored with recipient, template reference, text, the Glofox member identifier and the Glofox location identifier. The reply is "accepted" with a message identifier | `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L54-L71` |
| 6 | **First contact.** If this is the first non-failed outbound message from the company to this phone, a consent notice is created from a fixed template and sent first. The requested message is chained behind it | `gymsales/app/models/external_whatsapp.rb:L126-L130`, `gymsales/app/models/external_whatsapp.rb:L135-L172`, `gymsales/app/models/external_whatsapp.rb:L182-L189` |
| 7 | The notice says the recipient has consented to WhatsApp messages from the company and can reply STOP | `gymsales/app/models/template.rb:L29` |
| 8 | If the company has no consent template, a warning is raised and the requested message is sent without a notice | `gymsales/app/models/external_whatsapp.rb:L140-L145`, `gymsales/app/models/external_whatsapp.rb:L185` |
| 9 | The worker sends through Twilio. A template uses the provider's content identifier and variables; free text uses the body | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L75-L96` |
| 10 | On success the record becomes "sent" with the provider's message identifier | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L98-L103` |

**What this changes in [06](06-whatsapp-deep-dive.md).** That document said the session window is displayed by Glofox and not enforced. It is not enforced by Glofox; GymSales enforces it and answers with an error. `communications` treats such an error as a final outcome without telling the sender (`communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L622-L637`). So a free-text message outside the window is dropped quietly from the staff member's point of view. The allowance slot is given back in that case (`communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L591-L603`).

### D.1 Failures

| Failure | What GymSales does | Evidence |
|---|---|---|
| Twilio rejects the message | Record set to failed with the provider's error code. No retry. Status offered to Glofox | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L143-L167` |
| No WhatsApp number, no Twilio sub-account, or a template without a content identifier | Failed, no retry. Status offered to Glofox with a code that means "never reached the provider" | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L10-L14`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L169-L182` |
| Any other error | Retried up to three times by the job system, then reported as above | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L8`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L27-L35`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L184-L205` |
| The consent notice fails | The chained message is never sent. GymSales reports it to Glofox as not having reached the provider | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L16-L25` |

Glofox reserves a slot of the monthly allowance before it calls GymSales and releases it only when that call itself fails (see [06](06-whatsapp-deep-dive.md)). The failures in this table happen after GymSales has answered "accepted", so the slot stays used unless a status reaches Glofox. See section F.

## E. Templates and approval

| Fact | Evidence |
|---|---|
| Templates are GymSales records per company and channel. The partner API lists them 50 at a time, at most 100 | `gymsales/app/controllers/api/v1/templates_controller.rb:L19-L20`, `gymsales/app/controllers/api/v1/templates_controller.rb:L50-L56` |
| The approval status sent to Glofox is derived from one boolean: approved, or pending. "Rejected" is accepted as a filter value but is never returned | `gymsales/app/controllers/api/v1/templates_controller.rb:L18`, `gymsales/app/controllers/api/v1/templates_controller.rb:L51`, `gymsales/app/controllers/api/v1/templates_controller.rb:L126-L135` |
| That boolean and the provider's content identifier are form fields that an administrator sets | `gymsales/app/controllers/templates_controller.rb:L149`, `gymsales/app/controllers/admin/templates_controller.rb:L29` |
| No code reads the approval status from Twilio | Keyword search for the field name in `app`, `lib` and `config` of `gymsales`: only the form fields, serializers and the checks above |
| Three GymSales placeholders are translated to Glofox names before a template is returned | `gymsales/app/controllers/api/v1/templates_controller.rb:L13-L17`, `gymsales/app/controllers/api/v1/templates_controller.rb:L137-L141` |

A template marked approved in GymSales but not approved at the provider, or without a content identifier, passes the first check and fails at send time (section D.1).

## F. Status tracking and what reaches Glofox

| Fact | Evidence |
|---|---|
| Twilio status callbacks arrive on a GymSales route and are mapped to five states: queued, sent, delivered, failed, undelivered. "Read" is stored as delivered with a read flag | `gymsales/app/services/external_whatsapp_callback.rb:L35-L44`, `gymsales/app/workers/external_whatsapp/twilio_post_processing_worker.rb:L5-L32` |
| A status is offered to Glofox only for a message that came from Glofox **and** when a per-company feature switch is on | `gymsales/app/services/glofox_whatsapp_status_forwarder.rb:L27-L39` |
| GymSales' own consent notices are never forwarded | `gymsales/app/services/glofox_whatsapp_status_forwarder.rb:L1-L2` |
| The forward is a signed POST to a configured address followed by the location identifier, retried three times | `gymsales/app/lib/integrations/glofox/whatsapp_status_client.rb:L24-L47`, `gymsales/app/workers/glofox_whatsapp_status_worker.rb:L6-L23` |
| **Glofox side.** The only GymSales webhook route registered in `communications` is the inbound-message route. A status path appears only in a list of metric queries | `communications/cmd/communications/internal/usecases/webhook/handler.go:L116`, `communications/cmd/communications/commands/gather-honeycomb-sms-metrics/types.go:L136-L140` |

Confidence: CONFIRMED that the receiving route is absent at the analysed `communications` commit, which is one day older than the analysed GymSales commit. The GymSales code mentions a Glofox list of error codes that are not billable; no such list was found in `communications` either. Read together, the two sides look like a feature that is being built. That reading is an inference, not a finding.

Until a status reaches Glofox, `communications` knows only that GymSales accepted the message.

## G. Inbound messages, storage and retention

| Fact | Evidence |
|---|---|
| A reply arrives from Twilio on a GymSales route. The worker reads the message again from Twilio by its identifier before storing it | `gymsales/app/services/external_whatsapp_callback.rb:L29-L33`, `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L51-L57` |
| Only text is supported. A reply with media raises an error and is not retried | `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L3-L4`, `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L15` |
| The company is found from the Twilio sub-account of the receiving number. The member is found from the latest outbound message to that phone | `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L59-L71`, `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L80-L94` |
| The reply is stored and forwarded to Glofox, with three retries | `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L33-L42`, `gymsales/app/workers/glofox_inbound_message_worker.rb:L4`, `gymsales/app/workers/glofox_inbound_message_worker.rb:L31-L54` |
| Messages in both directions are stored in one table with phone numbers, text, status, read flag, the Glofox member identifier and the Glofox location identifier | `gymsales/db/schema.rb:L984-L1006` |
| Conversation history is served to Glofox from that table, including the text | `gymsales/app/controllers/api/v1/conversations/history_controller.rb:L35-L48`, `gymsales/app/controllers/api/v1/conversations/history_controller.rb:L76-L85` |

No job that deletes rows from this table was found (keyword search of the workers and scheduled tasks for the table name together with delete, destroy, purge, retention or cleanup). Retention is therefore unknown and, by the code read, unlimited. This adds one store to the question in gap §14: WhatsApp message text of Glofox members is held in another product's database.

Keyword replies such as STOP are not interpreted on this path in GymSales; the reply is passed to Glofox, which updates consent as described in [08](08-communication-preferences.md).

## H. Usage count

| Fact | Evidence |
|---|---|
| "Billable" means handed to the provider: a provider identifier and a sent time exist. Later delivery status does not change it | `gymsales/app/queries/outbound_whatsapp_usage.rb:L1-L3`, `gymsales/app/queries/outbound_whatsapp_usage.rb:L26-L32` |
| The count adds messages sent for Glofox and messages sent by GymSales itself for the same company. The consent notices from section D are not excluded | `gymsales/app/queries/outbound_whatsapp_usage.rb:L10-L12`, `gymsales/app/queries/outbound_whatsapp_usage.rb:L26-L40` |

Glofox keeps its own monthly counter and does not call this endpoint (section B). The two numbers can differ: GymSales counts its notices and its own messages, and Glofox counts every accepted request, including ones that later fail.

## I. Observations

Facts with their evidence. Whether each is acceptable is a decision for the owners of the two products.

| # | Observation | Evidence |
|---|---|---|
| I1 | A member's first WhatsApp message from a location is preceded by a notice that says the member has consented. Whether that statement is true depends on Glofox's own consent check, which GymSales does not see | `gymsales/app/models/external_whatsapp.rb:L135-L172`, `gymsales/app/models/template.rb:L29` |
| I2 | The first-contact rule looks at GymSales' own records. A member who opted out in Glofox and later opts in again is not sent a second notice | `gymsales/app/models/external_whatsapp.rb:L126-L130` |
| I3 | The Twilio callback routes for this path do not validate the provider's signature. The check is written and commented out. Inbound content is read again from Twilio, which limits what a forged inbound call can do; a forged status call is applied as received | `gymsales/app/services/external_whatsapp_callback.rb:L20-L27`, `gymsales/app/services/external_whatsapp_callback.rb:L64-L74`, `gymsales/app/workers/external_whatsapp/twilio_post_processing_worker.rb:L16-L32` |
| I4 | Template approval is a manually kept flag | Section E |
| I5 | Delivery outcomes do not reach Glofox at the analysed commits, so Glofox cannot show a failed WhatsApp message or return its allowance slot | Section F |
| I6 | Message text is stored in GymSales with no clean-up found | Section G |
| I7 | On a provider error the worker sends the recipient's phone number to the error-tracking service as extra data | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L157-L166` |
| I8 | Inbound replies with media are dropped | `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L15` |
| I9 | Glofox sends an idempotency key with every message. GymSales does not read it: the only mention in its code is an unused error helper. A repeated request, for example after a timeout, creates a second message | `communications/cmd/communications/internal/gymsales/client.go:L118-L134`, `communications/cmd/communications/internal/gymsales/client.go:L462-L468`, `gymsales/app/controllers/concerns/external_api_error_handler.rb:L50-L52` |

I3 and I9 were read from the code and were not tested. I9 rests on a keyword search for the key name in the GymSales `app` folder, route file and schema.

## J. Other links between the two products

These exist and were not analysed, because they are not part of sending or receiving a WhatsApp message.

| Link | Where it is visible |
|---|---|
| Glofox sends member records and consent changes to GymSales | Sender: [26](26-notifier-pusher-and-horus-sms.md), section F. Receiver: `gymsales/app/controllers/api/glofox/api_controller.rb:L5-L23` |
| GymSales reads a member's consent from Glofox | `gymsales/app/lib/integrations/glofox/member_consent.rb:L13-L22` |
| A service named after a GymSales migration is registered in the Glofox infrastructure | `gf-app-infra/variables.tf:L1335` |

The meeting transcript says the product behind this integration may be retired and that a direct WhatsApp integration is being considered (CONTEXT ONLY). Everything in sections C to H would then have to exist somewhere else.

## K. What was not read or not found

| Item | Status |
|---|---|
| The rest of the GymSales product | Out of scope |
| GymSales' own WhatsApp features for its users (campaigns, bulk sends, its own opt-out handling) | Not read. They use a different table and different workers |
| The conversation list and unread-status controllers | Listed, not read line by line |
| Twilio console settings for the WhatsApp senders | Not in code |
| Provider pricing, and how GymSales charges for these messages | NOT FOUND |
| GymSales deployment and environment values | Not read. Environment files were deliberately not opened |
| Whether the status switch is on for any company | Runtime data; not inspected |

## L. Key files

| # | File | Symbol | What to read it for |
|---|---|---|---|
| 1 | `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L23-L128` | `create` | Checks made before a message is accepted |
| 2 | `gymsales/app/models/external_whatsapp.rb:L83-L189` | `within_session_limit?`, `schedule_outbound_send` | Session window and the first-contact notice |
| 3 | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L37-L113` | `perform`, `send_whatsapp_message` | The Twilio call and failure handling |
| 4 | `gymsales/app/services/glofox_whatsapp_status_forwarder.rb:L16-L39` | `call`, `eligible?` | When a status is offered to Glofox |
| 5 | `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L11-L49` | `perform` | Inbound handling |
