# 10 — Chat deep dive

Confidence for this document: CONFIRMED for what the code and definitions contain at the pinned commits, unless a row says otherwise. Each "not found" rests on a keyword search of the thirteen Glofox repositories with vendored code left out; the searches are listed in section H. `gymsales` belongs to another product and was not searched for this document.

## A. Functional overview

**What the code contains.** Staff and a member exchange SMS and WhatsApp messages in a conversation view. Glofox's own support tools receive staff and location records.

**What was not found.** Live chat, a chat widget, chat between members, a chatbot. Section H lists what was searched for.

**Related documents.** The SMS and WhatsApp conversations are described with their channels in [03](03-sms-deep-dive.md), [06](06-whatsapp-deep-dive.md) and [15](15-announcements-and-supporting-capabilities.md); the support tools are also in [20](20-provider-integrations.md) and [17](17-notifier-pusher-and-horus-sms.md). The neighbouring areas have deep dives of their own: [09](09-in-app-deep-dive.md) for in-app communication, [11](11-voice-deep-dive.md) for voice, [12](12-video-deep-dive.md) for video and [13](13-forms-deep-dive.md) for forms.

## B. Architecture and workflow

### B.1 What exists: conversations over SMS and WhatsApp

Staff see a thread per member and can reply. The thread is built from the two messaging channels, not from a chat service.

| View | How it is built | Evidence |
|---|---|---|
| SMS conversation | Inbound messages from the Communications database, outbound read live from Twilio | `communications/cmd/communications/internal/usecases/conversations/service.go:L83-L135` |
| WhatsApp conversation | Read live from GymSales | `communications/cmd/communications/internal/usecases/whatsapp/conversations/service.go:L79-L116` |
| Unread counts | Behind one flag per channel | `communications/pkg/flag/interfaces/flags.go:L11-L12` |

Details are in [03](03-sms-deep-dive.md), [06](06-whatsapp-deep-dive.md) and [19](19-gymsales-side-of-whatsapp.md). Every message in such a thread is an SMS or a WhatsApp message, with that channel's consent rules, cost and delivery path. Nothing here is real-time: no socket or streaming connection to a client was found (section H, row 3).

### B.2 Support tools for studio staff are not a member channel

Two integrations carry the word "messaging" or "chat" in their vendor's description. Both serve Glofox's relationship with the studio, not the studio's relationship with its members.

| Tool | What Glofox code does | Who is sent | Evidence |
|---|---|---|---|
| Intercom | A runtime of `notifier-pusher` listens for three events. A new or updated user is created or updated at the vendor **only when the user's role is super-admin, admin, reception or trainer**; any other user is skipped. A location update creates or updates a company record | Staff: email, phone, name, role, sign-up time. Location: name, website, namespace, status, city, country, currency, time zone | `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L667-L703`, `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L16-L21`, `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L36-L40`, `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L64-L82`, `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L101-L112`, `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserUpdate.ts:L41-L45`, `glofox/packages/notifier-pusher/src/Domain/Task/IntercomCompanyUpdate.ts:L39-L56` |
| Intercom, from `gopkg` | The service that creates a location for a partner creates a company record at the vendor | Location | `gopkg/cmd/gympass-branch-creator/interfaces/command/create_intercom_company_command.go:L23-L36`, `gopkg/pkg/clients/external/intercom/client.go:L55` |
| Zendesk | When a client is created, the Core API creates an organisation and a user at the helpdesk; later it adds users only when they are administrators. The configuration is read in the production environment only. Desk can create or update the organisation | Location and its administrators | `api/app/Controller/Component/ZendeskComponent.php:L28-L35`, `api/app/Glofox/Domain/Clients/Legacy/LegacyCreateClientHandler.php:L453-L459`, `api/app/Controller/UsersController.php:L2388-L2394`, `gopkg/cmd/desk/usecases/studio/zendesk_org_creator.go:L36` |

The deployment of the Intercom runtime exists (`glofox/.circleci/deployment-config/notifier-pusher-integrations-intercom/platform.tfvars:L5-L6`). No analysed code sends a message through either tool or reads a conversation from them. HubSpot appears only as three source fields in the Desk onboarding request (`gopkg/cmd/desk/domain/onboard.go:L58-L60`).

Staff phone numbers and email addresses leave Glofox for a third party on this path. That is a data-sharing fact for the personal data map in [27](27-security-and-compliance.md), section 4.2.

### B.3 Words that look like chat and are not

| Where | What it is | Evidence |
|---|---|---|
| The automation action type "instant message" | An email sent at once by `automations`: today the two cancellation-request emails in [13](13-forms-deep-dive.md), section B.6 | `automations/triggers/src/main/java/com/glofox/automations/common/domain/entities/configurations/actions/ActionConfigurationType.java:L10`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/instant_actions/InstantActionSubtype.java:L10-L14` |
| "Chat completions" in `communications` | Part of the address of the model used for content moderation ([15](15-announcements-and-supporting-capabilities.md), section 2) | `communications/cmd/communications/internal/azureopenai/client.go:L17` |
| A "post message" call in Desk | An alert to a team channel for Glofox staff | `gopkg/cmd/desk/interfaces/slack.go:L15` |
| A messenger page field | A field of the Twilio Notify service model; nothing reads or sets it | `communications/cmd/communications/internal/model/sms.go:L221` |
| "Member service interaction" | A note that a partner integration writes on a lead's timeline; see [11](11-voice-deep-dive.md), section B.1 | `api/app/Glofox/Domain/Interactions/Requests/MemberCreateInteraction.php:L17-L73` |

## C. Where it touches the send paths

A reply in a conversation is an SMS or a WhatsApp message, with that channel's consent rules, cost and delivery path; see [03](03-sms-deep-dive.md) and [06](06-whatsapp-deep-dive.md). The support tools in section B.2 are not on a send path: no analysed code sends a message through either tool or reads a conversation from them.

## D. Sequence diagrams

### D.1 Staff open a conversation and reply

Drawn from the table in section B.1. The send path of the reply is in [03](03-sms-deep-dive.md) and [06](06-whatsapp-deep-dive.md).

```mermaid
sequenceDiagram
    autonumber
    participant S as Staff
    participant C as communications
    participant DB as Communications database
    participant TW as Twilio
    participant GS as GymSales
    S->>C: open the conversation with a member
    alt SMS thread
        C->>DB: read the inbound messages
        C->>TW: read the outbound messages live
    else WhatsApp thread
        C->>GS: read the thread live
    end
    C-->>S: one thread for the member
    S->>C: reply
    Note over C: The reply is an SMS or a WhatsApp message and takes that channel's send path
```

## E. Implementation walkthrough

### Recommended reading order

| Order | File | What to look for |
|---|---|---|
| 1 | `communications/cmd/communications/internal/usecases/conversations/service.go:L83-L135` | How the SMS conversation is built |
| 2 | `communications/cmd/communications/internal/usecases/whatsapp/conversations/service.go:L79-L116` | How the WhatsApp conversation is read |
| 3 | `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L16-L40` | Why members are not sent to the support tool |

## F. Limitations visible in code

Read from code and definitions. Nothing was tested or called.

| Limitation | Evidence | Why it matters |
|---|---|---|
| Staff email addresses and phone numbers are copied to two support tools | Section B.2 | Belongs in the record of third parties that receive personal data |

| Also stated above | Where |
|---|---|
| Nothing in the conversation view is real-time: no socket or streaming connection to a client was found | Section B.1; search in section H, row 3 |
| A GoHighLevel integration appears by name only. It is a place where forms, chat or calls could reach Glofox from outside; nothing in the analysed code confirms that | [13](13-forms-deep-dive.md), section B.7 |

## G. Ownership evidence

| Area | Team handle | Evidence |
|---|---|---|
| The conversation views, in the `communications` repository | `@glofoxinc/connect` | `communications/CODEOWNERS:L1-L2` |
| `notifier-pusher`, including the Intercom runtime | `@glofoxinc/platform` | `glofox/.github/CODEOWNERS:L7` |
| Helpdesk configuration | `@glofoxinc/locations-squad` | `api/CODEOWNERS:L2` |
| The `gopkg` services that create company and helpdesk records | Not identified: the repository has no `CODEOWNERS` file | Not applicable |

## H. Not found, and what was searched

**Not found.** Live chat, a chat widget for a website or the app, chat between members or between member and trainer inside the app, group chat, a chatbot or an assistant that answers members, and the chat vendors searched by name. Searches: rows 1 to 5 below.

Scope of every search: the thirteen Glofox repositories at the pinned commits; vendored code, package folders, lock files, build output, test fixtures and the `semantic-index` folders left out; letter case ignored. "Hits" names what matched, so that a reader can judge the search.

| # | Topic | Words searched | Hits |
|---|---|---|---|
| 1 | Live chat | live chat, chat widget, chat message, chat room | 2 files: framework locale strings |
| 2 | Chat vendors | drift, freshchat, crisp.chat, tawk, sendbird, stream chat, talkjs, twilio conversations, livechatinc, olark, tidio | 2 test files that use the word "drift" in its plain sense |
| 3 | Real-time connections | websocket, socket.io, server-sent events, eventsource, pusher.com, firebase database, ably, signalr | 42 files: indirect entries in dependency files, and false matches inside the type name "event source type" |
| 4 | Messenger apps | messenger, instagram dm, direct message | 8 files: the model field in section B.3 and its copy in the Twilio client; a Desk helper that posts alerts |
| 5 | Assistants | chatbot, chat bot, virtual assistant, ai agent, front desk agent, sales agent, copilot, anthropic, bedrock, llm, openai | 14 files: the moderation client in [15](15-announcements-and-supporting-capabilities.md), guidance files for coding tools, two notes about a partner, a developer tool |

The searches were run in one script, and the counts above are from that run.

Not read:

| Item | Status |
|---|---|
| `gymsales` | Not searched for these areas. It is another product; [19](19-gymsales-side-of-whatsapp.md) covers the WhatsApp path only. Whether that product has chat, call or form features is outside this package |
| The front ends: dashboard, member app, staff app, web portal, kiosk | Not among the analysed repositories. That no chat widget was found is a statement about the thirteen repositories that were searched |

## I. IPS template: the features this area touches

The IPS requirements template has six features: SMS, email, push notifications, WhatsApp, communication templates and consent management. Chat is not one of them. The rows below are repeated from [33](33-ips-template-prefill-glofox.md), section "Outside the six features of the template", and say where this area would show up if the team fills in the template.

| Area | What Glofox has | Template feature it touches |
|---|---|---|
| Chat | A staff conversation view built from SMS and WhatsApp messages. No live chat, widget or chatbot | SMS and WhatsApp |
| Support tools | Staff and location records are copied to two vendors' tools for Glofox's own support of studios | None. A data-sharing fact, not a channel |
