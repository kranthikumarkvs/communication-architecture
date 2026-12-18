# 15 — Announcements and supporting capabilities

Capabilities found while tracing the four channels that are not channels themselves. They live in the `communications` repository and would be affected by any change to it. Confidence: CONFIRMED unless a row says otherwise.

Chat, voice and video have deep dives of their own: [10](10-chat-deep-dive.md), [11](11-voice-deep-dive.md) and [12](12-video-deep-dive.md).

| Capability | What it is | Provider | Section |
|---|---|---|---|
| In-app announcements | News items a location shows its members inside the app | None | 1 |
| Content moderation | A check on message text before it is used | Azure OpenAI | 2 |
| Email attachment upload | Temporary storage for files attached to email | S3 | 3 |
| Email design editor sign-in | Session for the embedded visual editor | BeeFree | 4 |
| Conversations and unread counts | Two-way views over SMS and WhatsApp | Twilio, GymSales | 5 |
| Phone calls | A consent channel; staff can log a call on a lead and an automation can create a call task; nothing places calls | None | 6 |
| Mailing-list link | A two-way link with a mailing-list provider, in `notifier-pusher` and the Core API | Mailchimp | 6 |

---

## 1. In-app announcements

### A. Functional overview

A location's staff publish announcements: a title and content, optionally with a category, image, video, tags, a schedule and an audience restriction. Members see them in the app. Nothing is pushed to the member: the app asks for the list. Creating an announcement does not send a notification on any channel; the use case contains no publish or send call.

Who uses it: admins and super-admins create and remove announcements (`communications/cmd/communications/internal/usecases/announcements/apihandler.go:L95-L98`). Reading goes through list routes used by the apps; access is decided per user type from an access-control document, and when no such document exists the code defaults to allow (`communications/cmd/communications/internal/usecases/announcements/list_v20_announcements.go:L21-L33`).

### B. Technical architecture

| Component | Role | Evidence |
|---|---|---|
| API handler | Routes in the shape of the older Core API paths, plus internal routes and one newer ordering route | `communications/cmd/communications/internal/usecases/announcements/apihandler.go:L88-L106` |
| Service | Count, find, list, upsert, remove | `communications/cmd/communications/internal/usecases/announcements/service.go:L107-L166`, `communications/cmd/communications/internal/usecases/announcements/service.go:L248-L321` |
| Member list | Builds the per-member list for a location | `communications/cmd/communications/internal/usecases/announcements/list_branch_announcements.go:L22-L48` |
| Restriction pipeline | Hides content a member is not entitled to see | `communications/cmd/communications/internal/usecases/announcements/restrictions/pipeline.go:L12-L29`, `communications/cmd/communications/internal/usecases/announcements/restrictions/any_membership.go:L13-L28` |
| Wiring | Repositories on the Core DB, ordering on the Communications DB | `communications/cmd/communications/init.go:L424-L441` |

| Store | Database | Fields | Evidence |
|---|---|---|---|
| `announcements` | Core DB, shared with the monolith | `branch_id`, `namespace`, `active`, `type`, `title`, `content`, `category`, `image_url`, `video_url`, `tags`, `restrictions`, `author`, `scheduled`, timestamps | `communications/cmd/communications/internal/model/announcement.go:L79-L105` |
| `announcements_order` | Communications DB | `location_id`, `namespace`, `pinned_ids`, `updated_by`, `updated_at` | `communications/cmd/communications/internal/model/announcements_order.go:L8-L17` |

```mermaid
flowchart LR
    STAFF["Dashboard staff"] --> UP["upsert, remove, order routes"]
    APP["Member app"] --> LIST["list routes"]
    subgraph communications
        UP --> SVC["announcements service"]
        LIST --> SVC
        SVC --> RES["restriction pipeline"]
    end
    SVC --> ANN[("Core DB<br/>announcements")]
    SVC --> ORD[("Communications DB<br/>announcements_order")]
    RES --> MEM[("Core DB<br/>membership check")]
```

### C. End-to-end workflow

| # | Step | Evidence |
|---|---|---|
| 1 | An admin or super-admin posts to the upsert route. The service creates or updates the document and maps schedule and author | `communications/cmd/communications/internal/usecases/announcements/apihandler.go:L98`, `communications/cmd/communications/internal/usecases/announcements/service.go:L248-L321` |
| 2 | Staff with the right permission set the pinned order for a location | `communications/cmd/communications/internal/usecases/announcements/apihandler.go:L105-L106` |
| 3 | The member app requests the location's announcements | `communications/cmd/communications/internal/usecases/announcements/apihandler.go:L90-L91` |
| 4 | The service loads active announcements, puts pinned ones first, and applies restrictions for the viewer, including a membership check | `communications/cmd/communications/internal/usecases/announcements/list_branch_announcements.go:L22-L48`, `communications/cmd/communications/internal/usecases/announcements/list_branch_announcements.go:L123-L139` |
| 5 | Older route shapes that should no longer be called only report to the error tracker | `communications/cmd/communications/internal/usecases/announcements/apihandler.go:L122-L147` |

### D. Sequence

```mermaid
sequenceDiagram
    participant S as Staff
    participant A as communications announcements API
    participant D as Core DB
    participant M as Member app
    S->>A: POST announcements upsert
    A->>D: insert or update announcement
    M->>A: GET branches id announcements
    A->>D: find active announcements for the branch
    A->>A: pinned first, apply restrictions for this member
    A-->>M: list, with hidden content marked
```

### E. Notes for developers

- The routes reproduce Core API paths and response shapes so clients did not have to change. A code comment on the list function says so: `communications/cmd/communications/internal/usecases/announcements/list_branch_announcements.go:L22-L23`.
- The collection is the monolith's own. `communications` reads and writes it directly.
- The production route table sends the announcement paths to `communications` (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L249-L252`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L731-L734`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L968-L975`). Of the capabilities in this repository that reproduce Core API paths, this is the one whose production traffic has moved; message templates and consent paths still go to the Core API ([24](24-gateway-routing-and-exposure.md), section D).
- An announcement of type video must carry a video address, and the address must be a YouTube one (`communications/cmd/communications/internal/usecases/announcements/validation/upsert/rules.go:L12-L21`). The address is stored; nothing is uploaded, converted or played by Glofox code.
- A `wordpress_id` field and a dead route for a WordPress import remain from an older integration: `communications/cmd/communications/internal/model/announcement.go:L91`, `communications/cmd/communications/internal/usecases/announcements/apihandler.go:L138`.

### Not found

Push or email notification when an announcement is published; read receipts; per-member delivery records; localisation.

---

## 2. Content moderation

| Aspect | Finding | Evidence |
|---|---|---|
| Entry point | `POST /communications-internal/v1/messages/moderate`, API key | `communications/cmd/communications/internal/usecases/moderation/handler.go:L33-L40` |
| Caller | The Core API, which caches the answer for ten minutes | `api/app/Glofox/Domain/Communications/Services/CommunicationsClient.php:L91-L126` |
| How | Message text and a fixed prompt are sent to an Azure OpenAI chat-completions deployment | `communications/cmd/communications/internal/azureopenai/client.go:L17`, `communications/cmd/communications/internal/azureopenai/client.go:L117` |
| Switch | Feature flag `is-content-moderation-enabled` | `communications/pkg/flag/interfaces/flags.go:L8` |

Moderation is not part of the send paths in `communications`. A command that reaches a queue is not moderated there. Which Core API flows call it before publishing was not traced. PARTIALLY VERIFIED.

## 3. Email attachment upload

`POST /communications-internal/v1/upload-attachment` stores a file in S3 and returns its URL for use in a later email command (`communications/cmd/communications/internal/usecases/uploadattachment/handler.go:L34-L41`). The email handler downloads attachments at send time and deletes them after a successful send (`communications/cmd/communications/internal/usecases/sendmail/handler.go:L131-L153`). No expiry for attachments whose email is never sent was found in code. The bucket's own definition supplies one: every object expires after seven days (`gf-app-infra/modules.tf:L2710-L2718`, `gf-app-infra/modules/s3/main.tf:L41-L51`).

## 4. Email design editor sign-in

`POST /communications/v1/beefree/auth` returns an editor session for staff (`communications/cmd/communications/internal/usecases/beefree/apihandler.go:L25`). See [08](08-communication-templates-deep-dive.md).

## 5. Conversations and unread counts

| View | Source of messages | Evidence |
|---|---|---|
| SMS conversation | Inbound from the Communications DB; outbound read live from Twilio | `communications/cmd/communications/internal/usecases/conversations/service.go:L83-L135` |
| SMS conversation list and unread | Latest-message collection | `communications/cmd/communications/internal/usecases/conversations/apihandler.go:L70-L82` |
| WhatsApp conversation | Read live from GymSales | `communications/cmd/communications/internal/usecases/whatsapp/conversations/service.go:L79-L116` |
| Latest-message upsert for the older SMS path | Internal route called by Horus | `communications/cmd/communications/internal/usecases/latest_user_messages/handler.go:L46`, `horus/app/src/common/http/communicationsHttpClient.ts:L169` |

Unread tracking is behind two feature flags, one per channel (`communications/pkg/flag/interfaces/flags.go:L11-L12`). Details are in [03](03-sms-deep-dive.md) and [06](06-whatsapp-deep-dive.md).

This view is the nearest thing to chat in the analysed code. Every message in it is an SMS or a WhatsApp message. No live chat, chat widget, chat between members or chatbot was found ([10](10-chat-deep-dive.md)).

## 6. Present by name only

| Item | Finding |
|---|---|
| Phone calls | `phone_call` is a consent channel (`communications/cmd/communications/internal/model/consent_schema.go:L12-L17`). Staff can record a call on a lead as one of two interaction types (`api/app/Glofox/Domain/Interactions/InteractionIdentifier.php:L17-L31`), and an automation can create a task of type Call for staff (`automations/triggers/src/main/java/com/glofox/automations/triggers/domain/entities/configurations/actions/TaskType.java:L8-L16`). No code places, receives, records or measures a call. NOT FOUND in the analysed repositories. See [11](11-voice-deep-dive.md) |
| Mailing-list link | Traced. `notifier-pusher` writes members to the list and registers a webhook at the provider; the Core API receives subscribe and unsubscribe events on that webhook and sets email consent (`api/app/Config/routes/2.2/webhooks.php:L3-L12`, `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L24-L77`). No email is sent through the provider by any analysed code. See [17](17-notifier-pusher-and-horus-sms.md), section E. CONFIRMED |
| Twilio Notify | Notify services can be created during SMS provisioning behind a flag (`communications/pkg/flag/interfaces/flags.go:L13`). They are a sending path: the Twilio runtime of `notifier-pusher` sends the SMS of the older Horus path through a Notify service (`glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72`). See [17](17-notifier-pusher-and-horus-sms.md), section D. CONFIRMED as a sending path |
