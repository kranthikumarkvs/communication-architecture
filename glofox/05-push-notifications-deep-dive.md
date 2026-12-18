# 05 — Push notifications deep dive

Confidence for this document: CONFIRMED unless a row says otherwise.

**Update of 18 December 2026.** Three open points are now answered from the added repositories. The `users` service is the consumer that stores the device ([27](27-users-auth-and-audience-services.md), section B.1). `notifier-pusher` receives the push event but only forwards it to partners; it sends no push ([26](26-notifier-pusher-and-horus-sms.md), section F). The production route table sends the staff group-message path to the Core API, not to the handler described in section C.4 ([25](25-gateway-routing-and-exposure.md), section D).

## A. Functional overview

**What it does.** Delivers short text notifications to the Glofox member mobile apps on iOS (through Apple APNs) and Android (through Firebase Cloud Messaging), keeps a 14-day in-app notification feed per member, and records a per-send delivery log that staff can query.

**Two services share the work.**

- `communications` decides *whether* a member should get a push: it checks the member, the device, consent and the app bundle, then emits an event.
- `push-notifications` (a separate binary in the same repository) decides *how* to deliver: it picks the APNs certificate and topic, splits devices by platform, calls the providers and stores the result.

**Who initiates a push.**

| Initiator | Entry point | Evidence |
|---|---|---|
| Automation workflow or campaign | `SEND_PUSH` command on the commands topic | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/push/PushActionExecutor.java:L76-L98`, `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/automations_send_push.go:L19-L20` |
| Staff group message | `POST /{apiVersion}/branches/{branchId}/push-notifications/group-messages` on `push-notifications` | `communications/cmd/push-notifications/usecases/pushnotification/legacy_http_group_message.go:L21-L88` |
| Administrator send to device tokens | `POST /PushNotifications/sendToDevices` on `push-notifications` | `communications/cmd/push-notifications/usecases/pushnotification/legacy_http_send_to_devices.go:L14-L69` |
| Core API | Publishes `MOBILE_NOTIFICATION_INITIATED` directly | `api/app/Glofox/Domain/Notifications/Services/NotificationsPublisher.php:L19-L23` |
| Other services | Any publisher of `MOBILE_NOTIFICATION_INITIATED` on the events topic | PARTIALLY VERIFIED. The contract lists the event; other publishers are outside these repositories |

**One device per member.** Recipient queries read a single `device` object on the member record (`device.id`, `device.bundle`): `communications/cmd/push-notifications/interfaces/notification_users_repository.go:L18-L27`. The `SEND_PUSH` path sends to exactly one device token per member: `communications/cmd/communications/internal/usecases/sendpush/service.go:L355-L366`.

## B. Technical architecture

| Component | Repository and binary | Role | Evidence |
|---|---|---|---|
| Push action executor | `automations` | Consent pre-check, publishes `SEND_PUSH` | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/push/PushActionExecutor.java:L76-L108` |
| Send-push consumer | `communications`, binary `communications` | Reads `communications-send-push-<env>` with 10 workers | `communications/cmd/communications/internal/queue/pushconsumer.go:L17-L20`, `communications/cmd/communications/internal/queue/pushconsumer.go:L105-L114` |
| Send-push service | `communications`, binary `communications` | Eligibility, bundle resolution, feed record, event publish | `communications/cmd/communications/internal/usecases/sendpush/service.go:L118-L137` |
| Device API | `communications`, binary `push-notifications` | Register and unregister a device | `communications/cmd/push-notifications/usecases/device/http.go:L30-L37` |
| Notifications consumer | `communications`, binary `push-notifications` | Reads `push_notifications-<env>`, calls FCM and APNs | `communications/cmd/push-notifications/usecases/notification/consumer.go:L78-L153` |
| Legacy send APIs | `communications`, binary `push-notifications` | Staff group message, send to devices | `communications/cmd/push-notifications/init.go:L25-L64` |
| Feed and status APIs | `communications`, binary `push-notifications` | Member feed, per-branch delivery log | `communications/cmd/push-notifications/usecases/pushnotification/http.go:L61-L66`, `communications/cmd/push-notifications/usecases/notification/http.go:L29-L33` |
| APNs client | `communications`, shared package | HTTP/2 client using a certificate per app | `communications/pkg/clients/apple/interfaces/apns.go:L41-L43` |
| Core API push routes | `api` | Older routes for the same functions | `api/app/Config/routes/2.3/notifications.php:L7-L10`, `api/app/Config/routes/2.1/notifications.php:L6-L8` |

```mermaid
flowchart TB
    AUTO["automations<br/>PushActionExecutor"]
    STAFF["Dashboard staff"]
    APP["Member mobile app"]
    CORE["api<br/>NotificationsPublisher"]

    subgraph COMMS["communications binary"]
        PCONS["send-push consumer"]
        PSVC["sendpush service"]
    end

    subgraph PN["push-notifications binary"]
        DEV["device API"]
        LEG["legacy send APIs"]
        NCONS["notifications consumer"]
        FEED["feed and status APIs"]
    end

    CMD(["SNS commands topic"])
    EVT(["SNS events topic"])
    REG(["SNS device-registration topic"])
    Q1[["communications-send-push queue"]]
    Q2[["push_notifications queue"]]
    COREAPI["Core API HTTP"]
    MAIN[("Core DB<br/>users, push_notifications")]
    PUSHER[("pusher DB<br/>logs")]
    S3[("S3<br/>APNs certificates")]
    FCM["Firebase Cloud Messaging"]
    APNS["Apple APNs"]
    USERS["users<br/>standard consumer"]

    AUTO --> CMD --> Q1 --> PCONS --> PSVC
    PSVC --> COREAPI
    PSVC --> MAIN
    PSVC --> EVT
    STAFF --> LEG --> MAIN
    LEG --> EVT
    CORE --> EVT
    EVT --> Q2 --> NCONS
    NCONS --> S3
    NCONS --> FCM
    NCONS --> APNS
    NCONS --> PUSHER
    APP --> DEV --> REG --> USERS --> MAIN
    APP --> FEED --> MAIN
    STAFF --> FEED
    FEED --> PUSHER
```

## C. End-to-end workflow

### C.1 Device registration

| # | What happens | Evidence |
|---|---|---|
| 1 | The app calls `POST /v3.0/push-notifications/devices` with device ID (the push token), OS, bundle and app version. Only a member token is accepted; user and location come from the token | `communications/cmd/push-notifications/usecases/device/http.go:L76-L131` |
| 2 | The service publishes `REGISTERED_DEVICES_UPDATED` to the device-registration topic. It writes nothing itself | `communications/cmd/push-notifications/usecases/device/service.go:L27-L30`, `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/push_notifications_registered_devices_updated.go:L19-L20` |
| 3 | The standard consumer of the `users` service reads the event from the `users-standard` queue and updates the `device` field of the member record. It keeps the first device in the list only. The update is applied only when the event's registration time is newer than the stored one, so a late or repeated delivery cannot overwrite a newer device. An empty list sets the device to null | `users/cmd/users/main.go:L125-L147`, `users/cmd/users/internal/device/internal/handler/handler.go:L26-L55`, `users/cmd/users/internal/device/service.go:L23-L30`, `users/cmd/users/internal/device/internal/repository/repository.go:L40-L71`. Queue definition: `gf-app-infra/modules.tf:L1375-L1386` |
| 4 | `DELETE /v3.0/push-notifications/devices` publishes the same event with no device, which the code comment says removes all devices | `communications/cmd/push-notifications/usecases/device/service.go:L32-L40` |

Because the write is asynchronous and done in another service, a push sent immediately after registration may not find the device. If the consumer fails twice the event moves to a dead-letter queue, and no alarm for that queue was found in the alarm repository ([24](24-messaging-infrastructure-and-alerting.md), section H); the member then stays without a device until the app registers again. The handler writes the whole event, including the device token, to its log (`users/cmd/users/internal/device/internal/handler/handler.go:L29`).

### C.2 `SEND_PUSH`: deciding eligibility

`Service.SendPush`, `communications/cmd/communications/internal/usecases/sendpush/service.go:L118-L137`.

| # | Step | Evidence | If it fails |
|---|---|---|---|
| 1 | Load the member from Core API (active flag, device, consent, `receive_marketing`) | `communications/cmd/communications/internal/usecases/sendpush/service.go:L227-L245` | Lookup error: retried. Not found: skipped |
| 2 | Skip when the member is inactive, has no device, or the message is marketing and the member has no push consent | `communications/cmd/communications/internal/usecases/sendpush/service.go:L294-L305` | Acknowledged, nothing sent |
| 3 | Push consent is true when `receive_marketing` is true **or** `consent.push.active` is true | `communications/cmd/communications/internal/usecases/sendpush/service.go:L307-L314` | — |
| 4 | Load the location (name, namespace, Android-uses-FCM flag) | `communications/cmd/communications/internal/usecases/sendpush/service.go:L247-L258` | Retried |
| 5 | Resolve the app bundle: the device's bundle if it has one, else the first non-shared bundle registered for the namespace, else the shared default | `communications/cmd/communications/internal/usecases/sendpush/service.go:L211-L225`, `communications/cmd/communications/internal/usecases/sendpush/service.go:L316-L330` | Retried |
| 6 | Notification ID: the campaign's `sub_entity_id` when present, otherwise random | `communications/cmd/communications/internal/usecases/sendpush/service.go:L161-L170` | Retried |
| 7 | Write the in-app feed record (best effort) | `communications/cmd/communications/internal/usecases/sendpush/service.go:L174-L183` | Logged only |
| 8 | Publish `MOBILE_NOTIFICATION_INITIATED` to the events topic | `communications/cmd/communications/internal/usecases/sendpush/service.go:L128-L134`, `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/push_notifications_mobile_notification_initiated.go:L19-L20` | Retried |
| 9 | Write an interaction on the member (best effort) | `communications/cmd/communications/internal/usecases/sendpush/service.go:L139-L156` | Logged only |

Push consent here is read from the Core API member record, not from the schema-based consent service. Transactional push is not consent-gated.

### C.3 Delivery

`NotificationsConsumer.Handle`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L78-L153`.

| # | Step | Evidence |
|---|---|---|
| 1 | Parse the SNS envelope and the event; require a branch ID | `communications/cmd/push-notifications/usecases/notification/consumer.go:L81-L110` |
| 2 | For two hardcoded customer namespaces, and only when a feature flag is on, drop recipients who use that customer's own custom app | `communications/cmd/push-notifications/usecases/notification/custom_app_skip.go:L18-L73` |
| 3 | Split device tokens by length: 64 characters or fewer is treated as iOS, longer as Android | `communications/cmd/push-notifications/usecases/notification/consumer.go:L238-L257` |
| 4 | Choose the APNs certificate and topic (see E) | `communications/cmd/push-notifications/usecases/notification/consumer.go:L162-L209` |
| 5 | Android: send each token individually through the Firebase Admin SDK, in loops of at most 500 | `communications/cmd/push-notifications/usecases/notification/consumer.go:L301-L357`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L565-L617` |
| 6 | iOS: load the certificate from S3 and send through APNs | `communications/cmd/push-notifications/usecases/notification/consumer.go:L359-L440` |
| 7 | Save one log document per platform with success and failure counts and per-device provider feedback | `communications/cmd/push-notifications/usecases/notification/consumer.go:L507-L514`, `communications/cmd/push-notifications/domain/notification_entry.go:L24-L46` |

**Provider failures are not retried.** FCM and APNs errors are logged and counted, and the message is acknowledged (`communications/cmd/push-notifications/usecases/notification/consumer.go:L341-L347`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L398-L415`). The handler returns an error, and so triggers redelivery, only for an unparseable message, a missing branch ID, a failed custom-app lookup, or a failure reading a certificate that exists.

**Invalid tokens are recorded, not cleaned up.** FCM errors are classified as `UNREGISTERED`, `INVALID_ARGUMENT` or `UNKNOWN` and stored in the log (`communications/cmd/push-notifications/usecases/notification/consumer.go:L588-L605`). No code removes a dead token from the member record. Not found in the analysed repositories; the `users` service, which owns the device field, was searched on 18 December for cleanup of unregistered or invalid device tokens and has none (it changes the field only on a registration event).

### C.4 Staff group message and send to devices

| # | Group message | Evidence |
|---|---|---|
| 1 | Requires a staff token for the same branch | `communications/cmd/push-notifications/usecases/pushnotification/legacy_http_group_message.go:L43-L73` |
| 2 | `overwriteMarketing=false` means the message is marketing and consent is enforced in the database query: active members with a device and either `receive_marketing` or `consent.push.active` | `communications/cmd/push-notifications/usecases/pushnotification/group_message_service.go:L81-L102`, `communications/cmd/push-notifications/interfaces/notification_users_repository.go:L378-L391` |
| 3 | A feed record is saved per recipient | `communications/cmd/push-notifications/usecases/pushnotification/group_message_service.go:L117-L128` |
| 4 | Recipients are grouped by resolved bundle and published in batches as `MOBILE_NOTIFICATION_INITIATED` | `communications/cmd/push-notifications/usecases/pushnotification/mobile_notification_publish.go:L29-L62`, `communications/cmd/push-notifications/usecases/pushnotification/mobile_notification_publish.go:L84-L132` |
| 5 | A batch that fails to publish is logged; the response reports failure but earlier batches have already gone | `communications/cmd/push-notifications/usecases/pushnotification/mobile_notification_publish.go:L122-L131` |

`sendToDevices` follows the same shape but starts from device tokens, needs an administrator, and applies a roaming-member filter: `communications/cmd/push-notifications/usecases/pushnotification/send_to_devices_service.go:L59-L127`.

**Which implementation receives production traffic.** The route tables read on 18 December answer this for routing. In production the path `/2.3/branches/{branch}/push-notifications/` and below goes to the Core API, and `POST /PushNotifications/sendToDevices` goes to a backend named `php-parity` that is not in the analysed repositories (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1071-L1072`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L261-L278`). The group-message route reaches `push-notifications` only in the table for the other environments (`gf-routing-infra/configs/routes/apigw-routing-non-plat.tfvars:L1425-L1426`). So the steps in the table above describe code that, by these definitions, does not serve production group messages yet; the Core API implementation does. The device and feed routes under `/v3.0` do go to `push-notifications` in production (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1397-L1404`).

**The Core API implementation of the group message** (read on 18 December because it is the one the production table points to):

| # | What the code does | Evidence |
|---|---|---|
| 1 | Route for version 2.3, behind a gate that checks the caller may view the branch. The request class is staff only and requires `message`, `overwrite_marketing` and `user_ids` | `api/app/Config/routes/2.3/notifications.php:L6-L16`, `api/app/Glofox/Domain/Notifications/Http/Requests/SendGroupMessageRequest.php:L13-L26` |
| 2 | One validator: the request is rejected when any selected member belongs to a different namespace than the caller | `api/app/Glofox/Domain/Notifications/Providers/NotificationsServiceProvider.php:L22-L29`, `api/app/Glofox/Domain/Notifications/Validation/Validators/UserNamespaceValidator.php:L27-L41` |
| 3 | Recipients are the selected members who are active and have a device. Unless `overwrite_marketing` is true, they must also have `receive_marketing` or push consent. The query has no branch condition; step 2 is the only scope check on the member list | `api/app/Glofox/Domain/Notifications/UseCase/SendGroupMessage.php:L36-L48`, `api/app/Glofox/Domain/Notifications/UseCase/SendGroupMessage.php:L70-L79`, `api/app/Glofox/Domain/Users/Repositories/UsersRepository.php:L1021-L1038` |
| 4 | A feed record is saved per recipient | `api/app/Glofox/Domain/Notifications/UseCase/SendGroupMessage.php:L57-L62` |
| 5 | Recipients are split into batches of at most 1,000 devices and about 220 KB, and one `MOBILE_NOTIFICATION_INITIATED` event is published per batch. The event carries an `authKey` read from the environment | `api/app/Controller/Component/NotificationComponent.php:L227-L285`, `api/app/Controller/Component/NotificationComponent.php:L31-L34` |
| 6 | A batch that fails to publish is logged and the later batches are still attempted. The response reports failure with the first error. Nothing retries the failed batch | `api/app/Controller/Component/NotificationComponent.php:L287-L310` |

The consent rule and the bypass flag are the same as in the `push-notifications` handler, so observation A5 in [14](14-security-and-compliance.md) applies to both. From step 5 onward delivery is the path in section C.3. The Core API send-to-devices action has the same shape (`api/app/Controller/PushNotificationsController.php:L612-L682`); its production route points to `php-parity`, so which code serves it is not determinable from the analysed repositories.

Setting `overwriteMarketing=true` bypasses consent. The caller decides; nothing verifies that the content is transactional.

### C.5 Feed and delivery log

| Endpoint | Purpose | Auth in code | Evidence |
|---|---|---|---|
| `GET /v3.0/members/{userID}/push-notifications` | Member's in-app feed, paginated | JWT | `communications/cmd/push-notifications/usecases/pushnotification/http.go:L61-L66` |
| `GET /{apiVersion}/branches/{branchId}/users/{userId}/notifications` | Same feed in the Core API response format | JWT | `communications/cmd/push-notifications/usecases/pushnotification/legacy_http.go:L41-L50` |
| `GET /v1/status_range/{branchID}/{startDate}/{endDate}` | Delivery log for a branch and date range | **None registered on the route** | `communications/cmd/push-notifications/usecases/notification/http.go:L29-L33` |

No gateway route for `status_range` exists in either gateway repository (keyword search), so by those definitions the unauthenticated route is reachable only from inside the private network: [25](25-gateway-routing-and-exposure.md), section C.

The feed collection has a 14-day TTL, stated in a code comment; the index itself is not created in this repository: `communications/cmd/push-notifications/interfaces/push_notifications_repository.go:L44-L46`.

**The Core API also serves the feed (second pass of 18 December 2026).** The Core API has its own implementation of the member's list, on a route for versions 2.1 and 2.2 and on an older route: `api/app/Config/routes/2.1/notifications.php:L5-L16`, `api/app/Glofox/Domain/Notifications/Http/NotificationsController.php:L46-L92`, `api/app/Config/routes.php:L382-L391`. It returns notifications addressed to the member or broadcast to the location, newest first, and leaves out marketing ones unless the member has opted in for marketing. The production route table sends the older path and a version 2.0 path to the Core API, and the version 3 path to `push-notifications` (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L279-L282`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L470-L473`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1397-L1404`). Neither implementation keeps a read state for a feed entry. See [29](29-in-app-deep-dive.md), section B.1.

## D. Sequence diagrams

### D.1 Automation push

```mermaid
sequenceDiagram
    autonumber
    participant A as automations
    participant C as communications API
    participant S as SNS commands topic
    participant W as communications consumer
    participant K as Core API
    participant E as SNS events topic
    participant P as push-notifications
    participant F as FCM
    participant N as APNs
    participant L as pusher DB
    A->>C: GET consent-status, marketing only
    A->>S: SEND_PUSH
    S->>W: via communications-send-push queue
    W->>K: GET member with device and consent
    W->>W: active? device? consent?
    W->>K: GET location
    W->>E: MOBILE_NOTIFICATION_INITIATED
    E->>P: via push_notifications queue
    P->>P: split tokens, pick certificate and topic
    alt Android token
        P->>F: send message
        F-->>P: message id or error
    else iOS token
        P->>N: send with app certificate
        N-->>P: status per device
    end
    P->>L: insert log with feedback
```

### D.2 Staff group message

```mermaid
sequenceDiagram
    participant D as Dashboard
    participant P as push-notifications API
    participant M as Core DB
    participant E as SNS events topic
    participant Q as push-notifications consumer
    D->>P: POST group-messages, user ids, overwriteMarketing
    P->>M: find active recipients with device, consent filter if marketing
    P->>M: save feed record per recipient
    loop each bundle group and batch
        P->>E: MOBILE_NOTIFICATION_INITIATED
    end
    P-->>D: success or first publish error
    E-->>Q: deliver as in D.1
```

### D.3 Device registration

```mermaid
sequenceDiagram
    participant A as Member app
    participant P as push-notifications API
    participant T as SNS device-registration topic
    participant Q as users-standard queue
    participant U as users standard consumer
    participant M as Member record
    A->>P: POST v3.0 push-notifications devices
    P->>T: REGISTERED_DEVICES_UPDATED
    P-->>A: 201
    T->>Q: event
    Q->>U: receive
    U->>M: set device if this registration is newer
```

## E. Implementation walkthrough

### How the certificate and topic are chosen

White-label apps are identified by **bundle**; a location belongs to a **namespace**.

1. Start with the bundle in the event, or the shared default bundle when it is empty.
2. Build two candidate certificate paths in S3: one by namespace, one by bundle.
3. If the namespace certificate exists, use it. The topic becomes the bundle topic suffixed with the namespace, or the namespace alone for a stand-alone app.
4. Otherwise use the bundle certificate and the bundle topic.

Evidence: `communications/cmd/push-notifications/usecases/notification/consumer.go:L162-L209`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L259-L265`. Certificate lookups are cached in memory: `communications/cmd/push-notifications/usecases/notification/consumer.go:L267-L299`.

The certificate files are placed in S3 by the Desk mobile-apps tooling: `gopkg/cmd/desk/usecases/mobileapps/service.go:L80-L87`.

An expired or mismatched certificate surfaces as a TLS or `TopicDisallowed` error and is logged as a warning with a trace attribute, not raised: `communications/cmd/push-notifications/usecases/notification/consumer.go:L399-L408`.

### Android

One Firebase app is created per process from a single project ID and credentials file: `communications/cmd/push-notifications/usecases/notification/consumer.go:L516-L523`. The payload is a title (the location name) and a body. No data payload, image or deep link is set: `communications/cmd/push-notifications/usecases/notification/consumer.go:L581-L587`.

### iOS

The APNs client always targets the production host: `communications/pkg/clients/apple/interfaces/apns.go:L41-L43`. The payload carries alert, badge, sound and a `refreshAction` value: `communications/pkg/clients/apple/interfaces/apns.go:L68-L73`.

### Consumer settings in the platform environment

Six workers, one message per receive, 30-minute visibility timeout, two containers: `communications/.circleci/deployment-config/push-notifications/platform.tfvars:L8-L9`, `communications/.circleci/deployment-config/push-notifications/platform.tfvars:L33-L37`.

### Recommended reading order

| Step | File | Function | Purpose | Next |
|---|---|---|---|---|
| 1 | `communications/cmd/communications/internal/queue/pushconsumer.go:L105-L114` | `ConsumeSendPush` | Queue entry | 2 |
| 2 | `communications/cmd/communications/internal/usecases/sendpush/service.go:L118-L137` | `SendPush` | Orchestration | 3 |
| 3 | `communications/cmd/communications/internal/usecases/sendpush/service.go:L294-L314` | `ineligibleReason`, `hasPushConsent` | Eligibility | 4 |
| 4 | `communications/cmd/communications/internal/usecases/sendpush/service.go:L332-L368` | `buildMobileNotificationEvent` | Event contract | 5 |
| 5 | `communications/cmd/push-notifications/main.go:L144-L159` | `main` | Consumer wiring | 6 |
| 6 | `communications/cmd/push-notifications/usecases/notification/consumer.go:L78-L153` | `Handle` | Delivery orchestration | 7 |
| 7 | `communications/cmd/push-notifications/usecases/notification/consumer.go:L162-L209` | `resolvePushRoute` | Certificate and topic | 8 |
| 8 | `communications/cmd/push-notifications/usecases/notification/consumer.go:L565-L617` | `sendFirebaseV2` | FCM call | 9 |
| 9 | `communications/cmd/push-notifications/usecases/notification/consumer.go:L359-L440` | `sendToApple` | APNs call | 10 |
| 10 | `communications/cmd/push-notifications/usecases/device/http.go:L76-L131` | `registerDevice` | Token lifecycle | end |

## Limitations visible in code

| Limitation | Evidence |
|---|---|
| No retry of provider failures | `communications/cmd/push-notifications/usecases/notification/consumer.go:L341-L347` |
| No cleanup of unregistered tokens | Not found in the analysed repositories |
| Platform is guessed from token length | `communications/cmd/push-notifications/usecases/notification/consumer.go:L235-L257` |
| Title and body only; no deep links, images or data payloads | `communications/cmd/push-notifications/usecases/notification/consumer.go:L581-L587` |
| No provider topics, segments or scheduling | Not found. "Topic" in this code means the APNs app identifier |
| The whole event, including message text, device tokens and an `authKey` field, is written to the log | `communications/cmd/push-notifications/usecases/notification/consumer.go:L79-L88`, `communications/cmd/push-notifications/domain/notification_entry.go:L168-L198` |
| The `authKey` carried in the event is never checked by this consumer | `communications/cmd/push-notifications/usecases/pushnotification/mobile_notification_publish.go:L90-L98` |
| Delivery-log route has no authentication middleware | `communications/cmd/push-notifications/usecases/notification/http.go:L29-L33` |
| Device registration is finished by another service, asynchronously. One device per member; the newest registration wins; a failed update is parked without an alarm | `users/cmd/users/internal/device/service.go:L23-L30`, `users/cmd/users/internal/device/internal/repository/repository.go:L40-L71` |
| `notifier-pusher` also receives this event. It forwards it to partner webhooks that subscribed and sends no push, so there is no second push sender | `gf-app-infra/modules.tf:L641-L654`, `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L820-L833`. It does mean the push text can leave the platform to a partner endpoint |
| Staff group messages in production are served by the Core API. A batch that fails to publish there is not retried, and the member list is checked against the caller's namespace, not the branch | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1071-L1072`, `api/app/Controller/Component/NotificationComponent.php:L287-L310`, `api/app/Glofox/Domain/Notifications/Validation/Validators/UserNamespaceValidator.php:L27-L41` |

## IPS Part C answers for push notifications

| Question | Answer from code |
|---|---|
| Providers | Apple APNs with a certificate per app, and Firebase Cloud Messaging through the Firebase Admin SDK with one project. |
| Token registration and device lifecycle | Member app registers through `push-notifications`; the write to the member record is done by the `users` standard consumer. One device per member, newest registration wins. No expiry or cleanup logic found. |
| Topics or segments | Not found. Recipients are always explicit device tokens. |
| Rich content and deep links | Not found. Title and body, plus an iOS `refreshAction` string. |
| Legacy endpoints left | Yes. Core API response-format routes are re-implemented inside `push-notifications`, and the Core API still declares its own push routes. Which one receives traffic is decided by routing outside these repositories. |
