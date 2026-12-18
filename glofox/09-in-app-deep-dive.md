# 09 — In-app deep dive

Confidence for this document: CONFIRMED for what the code and definitions contain at the pinned commits, unless a row says otherwise. Each "not found" rests on a keyword search of the thirteen Glofox repositories with vendored code left out; the searches are listed in section H. `gymsales` belongs to another product and was not searched for this document.

## A. Functional overview

**What the code contains.** A notification feed for the member, announcements, a two-way conversation view for staff, and staff tasks that an automation can create.

**What was not found.** A message centre with read state, banners or pop-ups, guided tours. Section H lists what was searched for.

**Related documents.** The feed that the `push-notifications` binary serves is in [05](05-push-notifications-deep-dive.md); announcements and the conversation view are in [15](15-announcements-and-supporting-capabilities.md); what `automations` decides before an action is in [16](16-automations-send-decisions.md). The neighbouring areas have deep dives of their own: [10](10-chat-deep-dive.md) for chat, [11](11-voice-deep-dive.md) for voice, [12](12-video-deep-dive.md) for video and [13](13-forms-deep-dive.md) for forms.

## B. Architecture and workflow

### B.1 The member's notification feed

[05](05-push-notifications-deep-dive.md), section C.5, describes the feed that the `push-notifications` binary serves. The Core API holds a second implementation of the same feed.

| Implementation | Route | What it returns | Evidence |
|---|---|---|---|
| Core API, current action | `GET /{version}/branches/{branchId}/users/{userId}/notifications`, versions 2.1 and 2.2 | Notifications addressed to the member or broadcast to the location, newest first, 50 a page unless the caller asks otherwise. Marketing notifications are left out unless the member has opted in for marketing | `api/app/Config/routes/2.1/notifications.php:L5-L16`, `api/app/Glofox/Domain/Notifications/Http/NotificationsController.php:L46-L92`, `api/app/Glofox/Domain/Notifications/Requests/SearchNotifications.php:L18-L34` |
| Core API, older action | `/branch/{branch}/user/{user}/notifications`, with an optional date | The same list from a given date. Marketing notifications appear only when the member's older marketing flag is set | `api/app/Config/routes.php:L382-L391`, `api/app/Controller/PushNotificationsController.php:L854-L923` |
| `push-notifications` | `GET /v3.0/members/{userID}/push-notifications` | See [05](05-push-notifications-deep-dive.md), section C.5 | `communications/cmd/push-notifications/usecases/pushnotification/http.go:L61-L66` |

The current Core API action lives in a domain controller that the older controller extends (`api/app/Controller/PushNotificationsController.php:L37`). Owner of the folder: `@glofoxinc/connect` (`api/CODEOWNERS:L106`).

**Which one receives production traffic.** The production route table sends the older path and a version 2.0 path to the Core API (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L279-L282`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L470-L473`) and the version 3 path to `push-notifications` (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1397-L1404`). Which of them each app version calls is client behaviour and was not visible; see [30 §7](30-unknowns-and-gaps.md).

**Same store.** The newer service reads the `push_notifications` collection of the Core database (`communications/cmd/push-notifications/interfaces/push_notifications_repository.go:L53-L55`). The Core API reads through its own `PushNotification` model (`api/app/Model/PushNotification.php:L9`). That the two are one collection follows from the model's name and was not confirmed against a database. PARTIALLY VERIFIED.

The feed has no read state. A search for read markers, unread counts and badge counts found only the unread tracking of SMS and WhatsApp conversations, which belongs to the staff view in B.3 (its two flags: `communications/pkg/flag/interfaces/flags.go:L11-L12`; section H, row 4).

### B.2 Announcements

Described in [15](15-announcements-and-supporting-capabilities.md), section 1: staff publish news items, the member app asks for the list, and nothing is pushed (`communications/cmd/communications/internal/usecases/announcements/apihandler.go:L88-L106`). An announcement of type video must carry a YouTube address; see [12](12-video-deep-dive.md), section B.3.

### B.3 The conversation view for staff

Described in [15](15-announcements-and-supporting-capabilities.md), section 5, and repeated in [10](10-chat-deep-dive.md), section B.1, because it is the nearest thing to chat in the analysed code.

### B.4 Staff tasks created by an automation

An automation step has one of three action types: a message, a task, or an instant message (`automations/triggers/src/main/java/com/glofox/automations/common/domain/entities/configurations/actions/ActionConfigurationType.java:L7-L12`). The factory picks the executor from that type (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L37-L48`).

| # | Step | Evidence |
|---|---|---|
| 1 | A trigger or campaign step of type task reaches the task executor | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/task/TaskActionExecutor.java:L46-L52` |
| 2 | The executor builds a request: the member or lead the task is about, a name, a type, optional notes, a workflow label taken from the trigger's target type, and a due time at the end of the current day in the location's time zone | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/task/TaskActionExecutor.java:L75-L100`, `automations/common/src/main/java/com/glofox/automations/common/services/task_management/TaskRequest.java:L9-L21` |
| 3 | Unless the step is a dry run, the request is posted to the task-management service at `v1/locations/{locationId}/tasks`. A response outside the success range raises an error | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/task/TaskActionExecutor.java:L64-L72`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiTaskManagementClient.java:L50-L72` |
| 4 | The returned task identifier is stored with the execution record | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/task/TaskActionExecutor.java:L102-L109` |

A task step passes the same duplicate guard as a message step: the handler skips a target that the trigger has already handled before it picks the executor, and records the execution afterwards. It writes no interaction on the member's timeline for a task (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L60-L71`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L96-L99`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L152-L155`).

Task types are Email, Call, SMS, To-Do and Sales-Meeting (`automations/triggers/src/main/java/com/glofox/automations/triggers/domain/entities/configurations/actions/TaskType.java:L8-L16`). The type is a label for the staff member: a task of type "SMS" sends no SMS. The host and token of the service are settings (`automations/src/main/resources/application.properties:L145-L147`).

Of the 23 default workflow templates, six contain task steps: five tasks of type Call and three of type To-Do (counted by script over `automations/workflows/src/main/resources/templates/`). The lead-enquiry template holds a "Call lead" task ten minutes after the enquiry, switched off by default (`automations/workflows/src/main/resources/templates/default_status_lead_enquiry_workflow.json:L11-L25`).

What happens to a task after it is created is not visible. The task-management service is not among the analysed repositories: who sees the task, whether staff are notified, and how it is closed are unknown. What the definitions show about that service, by name only, is in the table below; see also [30 §25](30-unknowns-and-gaps.md).

| Service | Evidence that it exists | What it probably holds, and what is unknown |
|---|---|---|
| Task management | A public prefix `/task-management-api/v1/` (`gf-v3-infra/modules/http-api-gateway/main.tf:L640-L653`); the call from `automations` above; two events in the shared contract that describe it as the keeper of member journeys and lead campaigns (`communications/vendor/github.com/glofoxinc/message-libs-go/messages/taskmanagement/memberJourneyAddedV1.go:L84-L86`, `communications/vendor/github.com/glofoxinc/message-libs-go/messages/taskmanagement/leadCampaignMergeUserBatchV1.go:L8-L12`) | Who sees a task and whether anyone is notified |

```mermaid
flowchart LR
    TRG["automations<br/>trigger or campaign step"] --> FAC["action executor factory"]
    FAC -->|"message"| MSG["SMS, email, push or WhatsApp command"]
    FAC -->|"instant message"| INS["cancellation-request email"]
    FAC -->|"task"| TSK["task executor"]
    TSK -->|"POST tasks for the location"| TM["task-management service<br/>code not provided"]
    TM -.->|"not visible"| STAFF["Staff"]
    MSG --> COMMS["communications"]
    INS --> COMMS
```

## C. Where it touches the send paths

| Flow | Channel used | Consent treatment | Template source |
|---|---|---|---|
| Staff task | None | Not applicable | Not applicable |
| Feed entry | Written when a push is sent | Marketing entries are hidden from members who have not opted in | The push text |

## D. Sequence diagrams

### D.1 A member opens the notification list

Drawn from section B.1. Which path an app version calls is decided in the apps and was not visible.

```mermaid
sequenceDiagram
    autonumber
    participant APP as Member app
    participant GW as Routing gateway
    participant API as Core API
    participant PN as push-notifications
    participant DB as Core database
    APP->>GW: ask for the member's notifications
    alt older path or version 2.0 path
        GW->>API: production route to the Core API
        API->>DB: read through the PushNotification model
        API-->>APP: list, newest first, marketing entries left out unless the member opted in
    else version 3 path
        GW->>PN: production route to push-notifications
        PN->>DB: read the push_notifications collection
        PN-->>APP: list
    end
```

### D.2 An automation creates a staff task

Drawn from the steps in section B.4.

```mermaid
sequenceDiagram
    autonumber
    participant T as automations<br/>trigger or campaign step
    participant H as Action handler
    participant X as Task executor
    participant TM as Task-management service<br/>code not provided
    T->>H: step of type task
    H->>H: skip a target that the trigger has already handled
    H->>X: pick the executor for the type
    X->>X: build the task: who it is about, name, type, notes, due at the end of the day
    alt not a dry run
        X->>TM: POST the task for the location
        TM-->>X: task identifier, or an error outside the success range
        X->>H: store the identifier with the execution record
    end
    Note over TM: Who sees the task, and whether staff are notified, is not visible
```

## E. Implementation walkthrough

### Recommended reading order

| Order | File | What to look for |
|---|---|---|
| 1 | `api/app/Glofox/Domain/Notifications/Http/NotificationsController.php:L46-L92` | The Core API feed |
| 2 | `communications/cmd/push-notifications/usecases/pushnotification/http.go:L61-L66` | The feed route of `push-notifications` |
| 3 | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L37-L48` | Where a step becomes a message, a task or an instant message |
| 4 | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/task/TaskActionExecutor.java:L46-L109` | The task action |
| 5 | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiTaskManagementClient.java:L50-L72` | The call to the task-management service |

## F. Limitations visible in code

Read from code and definitions. Nothing was tested or called.

| Limitation | Evidence |
|---|---|
| The feed has no read state | Section B.1; search in section H, row 4 |
| Two implementations of the feed exist. Which of them each app version calls is client behaviour and was not visible | Section B.1; [30 §7](30-unknowns-and-gaps.md) |
| That the two implementations read one collection follows from the model's name and was not confirmed against a database. PARTIALLY VERIFIED | Section B.1 |
| Announcements are not pushed: the member app asks for the list | Section B.2; [15](15-announcements-and-supporting-capabilities.md), section 1 |
| A task step writes no interaction on the member's timeline | Section B.4 |
| What happens to a task after it is created is not visible: who sees the task, whether staff are notified, and how it is closed are unknown | Section B.4; [30 §25](30-unknowns-and-gaps.md) |

## G. Ownership evidence

| Area | Team handle | Evidence |
|---|---|---|
| Core API notifications, feed | `@glofoxinc/connect` | `api/CODEOWNERS:L106` |
| The `push-notifications` binary, in the `communications` repository | `@glofoxinc/connect` | `communications/CODEOWNERS:L1-L2` |
| `automations`, including the task action | `@glofoxinc/connect` | `automations/.github/CODEOWNERS:L1` |
| The task-management service | Not identified | Not applicable |

## H. Not found, and what was searched

**Not found.** A message centre or inbox for members other than the feed, read receipts or unread counts on the feed, banners, pop-ups, "what's new" notices, guided product tours and the vendors usually behind them. Searches: rows 1 to 4 below.

Scope of every search: the thirteen Glofox repositories at the pinned commits; vendored code, package folders, lock files, build output, test fixtures and the `semantic-index` folders left out; letter case ignored. "Hits" names what matched, so that a reader can judge the search.

| # | Topic | Words searched | Hits |
|---|---|---|---|
| 1 | In-app | in-app, in_app, inapp | 26 files: source names such as "member app" and "admin app" |
| 2 | Message centre | message centre, notification centre, notification bell, inbox | 1 file: a comment in an email view |
| 3 | Banners and tours | pop-up, what's new, product tour, appcues, pendo, userpilot, walkme, announcement banner, in-app banner | 15 files, all false matches inside longer words such as "depend on" |
| 4 | Read state | mark as read, is_read, read_at, unread, badge count | 57 files: the unread conversation code and flags of section B.3, and false matches on "is read only" |

The searches were run in one script, and the counts above are from that run.

Not read:

| Item | Status |
|---|---|
| The front ends: dashboard, member app, staff app, web portal, kiosk | Not among the analysed repositories. Which feed route each app version calls, and what a member or a staff member sees on a screen, was not visible |
| The task-management service | Not provided |

## I. IPS template: the features this area touches

The IPS requirements template has six features: SMS, email, push notifications, WhatsApp, communication templates and consent management. In-app communication is not one of them. The rows below are repeated from [33](33-ips-template-prefill-glofox.md), section "Outside the six features of the template", and say where this area would show up if the team fills in the template.

| Area | What Glofox has | Template feature it touches |
|---|---|---|
| In-app feed | A list of the notifications sent to a member, served by two implementations | Push notifications: a feed entry is written when a push is sent |
| In-app announcements | News items the app asks for; nothing is sent | None. See [15](15-announcements-and-supporting-capabilities.md) |
| Staff tasks | An automation can create a task for staff in place of a message | None: nothing reaches a member |
