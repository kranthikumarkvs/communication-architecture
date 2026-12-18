# 11 — Voice deep dive

Confidence for this document: CONFIRMED for what the code and definitions contain at the pinned commits, unless a row says otherwise. Each "not found" rests on a keyword search of the thirteen Glofox repositories with vendored code left out; the searches are listed in section H. `gymsales` belongs to another product and was not searched for this document.

## A. Functional overview

**What the code contains.** Staff log a call on a lead. An automation can create a "Call" task for staff. "Phone call" is a consent channel.

**What was not found.** Anything that places, receives, records or measures a call. Section H lists what was searched for.

**Related documents.** [15](15-announcements-and-supporting-capabilities.md), section 6, lists phone calls among the capabilities present by name only; the consent channel is part of [07](07-consent-management-deep-dive.md). The neighbouring areas have deep dives of their own: [09](09-in-app-deep-dive.md) for in-app communication, [10](10-chat-deep-dive.md) for chat, [12](12-video-deep-dive.md) for video and [13](13-forms-deep-dive.md) for forms.

## B. Architecture and workflow

### B.1 Staff can record that a call happened

A lead's timeline holds "interactions". Fifteen types exist. Two of them are calls: "called and connected" and "called and no answer" (`api/app/Glofox/Domain/Interactions/InteractionIdentifier.php:L17-L31`). Seven types can be entered by hand, the two call types among them (`api/app/Glofox/Domain/Interactions/Search/Filters/IsManual.php:L21-L29`); the others are written by the send paths in this package.

| # | Step | Evidence |
|---|---|---|
| 1 | Staff post an interaction for a lead: a type, an optional description and an optional time | `api/app/Config/routes/2.1/interactions.php:L5-L41`, `api/app/Glofox/Domain/Interactions/Http/InteractionsController.php:L132-L201` |
| 2 | The interaction is saved and an event is raised inside the Core API | `api/app/Glofox/Domain/Interactions/Http/InteractionsController.php:L186-L194` |
| 3 | The only listener moves a lead that is still "untouched" to "warm" on its first manual interaction. The version 2.3 use case does the same | `api/app/Glofox/Domain/Leads/Events/Providers/ListenerProvider.php:L34`, `api/app/Glofox/Domain/Leads/Events/Listeners/ConvertToWarm.php:L42-L60`, `api/app/Glofox/Domain/Interactions/UseCase/CreateInteractions.php:L73-L78` |

A second route, version 2.3, lets a partner integration write one more type, a "member service interaction", with a description of up to 1,000 characters. Staff cannot create that type; a caller with an integrator token can (`api/app/Config/routes/2.3/interactions.php:L5-L16`, `api/app/Glofox/Domain/Interactions/Requests/MemberCreateInteraction.php:L22-L31`, `api/app/Glofox/Domain/Interactions/Validation/Validators/CanCreateInteractionValidator.php:L53-L67`). This is how something outside Glofox, such as a call or chat tool run by a partner, could leave a trace on the lead. Which partners use it is runtime data.

Owner of the folder: `@glofoxinc/crm-ops` (`api/CODEOWNERS:L98`).

### B.2 An automation can ask staff to call

The task action in [09](09-in-app-deep-dive.md), section B.4, has a type "Call". Five of the eight task steps in the default workflow templates are of that type: a call for a new lead, a birthday call, and calls at 100, 250 and 500 visits. The task is a reminder for a person. Nothing dials.

### B.3 Phone call as a consent channel

`phone_call` is one of the channels in the consent schema (`communications/cmd/communications/internal/model/consent_schema.go:L12-L17`). A location can therefore record whether a member agreed to be phoned. No send path reads it, because no send path makes calls. See [07](07-consent-management-deep-dive.md).

### B.4 Phone numbers that could carry voice

The Twilio number model used by Desk has a voice capability flag and a voice address field (`gopkg/pkg/clients/sms/domain/twilio.go:L11-L15`, `gopkg/pkg/clients/sms/domain/twilio.go:L35`). They mirror what the provider returns for a number. No analysed code sets a voice address or handles a voice request.

## C. Where it touches the send paths

The call task is the staff task of [09](09-in-app-deep-dive.md), section B.4.

| Flow | Channel used | Consent treatment | Template source |
|---|---|---|---|
| Call logged by staff | None | Not checked: the consent channel for phone calls is not read when an interaction is saved | Not applicable |
| Staff task | None | Not applicable | Not applicable |

## D. Sequence diagrams

### D.1 Staff log a call on a lead

Drawn from the steps in section B.1.

```mermaid
sequenceDiagram
    autonumber
    participant S as Staff
    participant API as Core API
    participant DB as Core database
    participant L as Lead listener
    S->>API: post an interaction for a lead: type, optional description and time
    API->>DB: save the interaction
    API->>L: raise an event inside the Core API
    L->>DB: on the first manual interaction, move an untouched lead to warm
    Note over API: The member's consent for phone calls is not read
```

## E. Implementation walkthrough

### Recommended reading order

| Order | File | What to look for |
|---|---|---|
| 1 | `api/app/Glofox/Domain/Interactions/InteractionIdentifier.php:L17-L31` | Everything a lead's timeline can hold |
| 2 | `api/app/Glofox/Domain/Interactions/Http/InteractionsController.php:L132-L201` | Where staff post an interaction |
| 3 | `communications/cmd/communications/internal/model/consent_schema.go:L12-L17` | The consent channel for phone calls |
| 4 | `automations/triggers/src/main/java/com/glofox/automations/triggers/domain/entities/configurations/actions/TaskType.java:L8-L16` | The task types, "Call" among them |

## F. Limitations visible in code

Read from code and definitions. Nothing was tested or called.

| Limitation | Evidence | Why it matters |
|---|---|---|
| A call logged by staff is not checked against the member's consent for phone calls | Sections B.1 and B.3 | The consent channel exists but nothing enforces or even reads it |

| Also stated above | Where |
|---|---|
| Which partners write a "member service interaction" is runtime data | Section B.1 |
| The voice fields of the Twilio number model mirror what the provider returns. No analysed code sets a voice address or handles a voice request | Section B.4 |

## G. Ownership evidence

| Area | Team handle | Evidence |
|---|---|---|
| Interactions, including call logging | `@glofoxinc/crm-ops` | `api/CODEOWNERS:L98` |
| `automations`, including the task action | `@glofoxinc/connect` | `automations/.github/CODEOWNERS:L1` |

## H. Not found, and what was searched

**Not found.** Placing or receiving calls, a call script or call response document, call recording, voicemail, an interactive voice menu, text to speech, click to call, call duration or outcome tracking beyond the two interaction types, and the telephony vendors searched by name. Searches: rows 1 to 3 below.

Scope of every search: the thirteen Glofox repositories at the pinned commits; vendored code, package folders, lock files, build output, test fixtures and the `semantic-index` folders left out; letter case ignored. "Hits" names what matched, so that a reader can judge the search.

| # | Topic | Words searched | Hits |
|---|---|---|---|
| 1 | Telephony | twiml, voiceresponse, voice_url, call_sid, calls.create, createcall, outbound call, inbound call, click to call, telephony, voicemail, ivr, text to speech, tts | 6 files: the Twilio number model in section B.4, and false matches on "invoice response" |
| 2 | Telephony vendors | aircall, ringcentral, vonage, nexmo, plivo, dialpad, talkdesk, bandwidth.com, sinch | None |
| 3 | Call handling | sip, pbx, dialer, call recording, call log, phone system, missed call | 2 files: a test fixture text and a test name, both unrelated |

The searches were run in one script, and the counts above are from that run.

Not read:

| Item | Status |
|---|---|
| `gymsales` | Not searched for these areas. It is another product; [19](19-gymsales-side-of-whatsapp.md) covers the WhatsApp path only. Whether that product has chat, call or form features is outside this package |
| The rest of the Core API `Leads` and `Interactions` folders: search filters, exports, the summary | Listed, not read |

## I. IPS template: the features this area touches

The IPS requirements template has six features: SMS, email, push notifications, WhatsApp, communication templates and consent management. Voice is not one of them. The rows below are repeated from [33](33-ips-template-prefill-glofox.md), section "Outside the six features of the template", and say where this area would show up if the team fills in the template.

| Area | What Glofox has | Template feature it touches |
|---|---|---|
| Voice | Staff log calls; an automation can create a call task; nothing dials | Consent management only: "phone call" is a consent channel that nothing reads |
