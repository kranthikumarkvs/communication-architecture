# 15 — Cross-repository dependencies

Confidence for this document: CONFIRMED for code in the five repositories. Anything about a service whose repository was not provided is labelled.

Queue and topic names contain an environment suffix, written here as `<env>`.

## 1. Dependency map

```mermaid
flowchart TB
    subgraph provided["Repositories analysed"]
        API["api<br/>Core API, PHP"]
        AUTO["automations<br/>Java"]
        COMMS["communications<br/>Go: API, consumers"]
        REP["communications-reports<br/>Go, same repo"]
        PN["push-notifications<br/>Go, same repo"]
        HORUS["horus<br/>TypeScript"]
        DESK["gopkg desk<br/>Go"]
    end
    subgraph missing["Referenced but not provided"]
        NP["notifier-pusher"]
        USERS["users service"]
        GS["GymSales"]
        IRIS["Iris flag service"]
        AN["analytics service"]
        CRM["external-crm-integrations"]
        FE["dashboard, member app,<br/>Desk front end"]
    end
    CMD(["commands topic"])
    EVT(["events topic"])
    WHT(["webhooks topic"])
    DRT(["device-registration topic"])
    COREDB[("Core DB")]

    AUTO -- "SendEmailV1, SendSMSV1,<br/>SEND_PUSH, SEND_WHATSAPP" --> CMD
    API -- "SendEmailV1,<br/>SEND_EMAIL_TO_ADDRESS" --> CMD
    USERS -. "SEND_EMAIL_FROM_TEMPLATE,<br/>NEW_MEMBER_ADDED" .-> CMD
    COMMS -- "own API fan-out,<br/>consent commands" --> CMD
    CMD --> COMMS
    CMD -- "UpdateUserConsentCommandV1" --> API
    COMMS -- "MOBILE_NOTIFICATION_INITIATED" --> EVT
    API -- "MOBILE_NOTIFICATION_INITIATED,<br/>CONSENT_UPDATED" --> EVT
    HORUS -- "SMS_TRIGGERED" --> EVT
    PN -- "MOBILE_NOTIFICATION_INITIATED" --> EVT
    EVT --> PN
    EVT -.-> NP
    EVT -.-> CRM
    COMMS -- "CommunicationsWebhookEventV1" --> WHT --> REP
    PN -- "REGISTERED_DEVICES_UPDATED" --> DRT -.-> USERS

    AUTO -- "HTTP consent-status" --> COMMS
    API -- "HTTP consents, schemas,<br/>moderation, attachments" --> COMMS
    HORUS -- "HTTP consent, config,<br/>latest message" --> COMMS
    DESK -- "HTTP SMS configuration" --> COMMS
    DESK -- "HTTP credits, bundles" --> HORUS
    COMMS -- "HTTP members, locations,<br/>interactions, dictionary" --> API
    PN -- "HTTP users" --> API
    REP -. "HTTP HQ insights" .-> AN
    COMMS -. "HTTP" .-> GS
    COMMS -. "HTTP flags" .-> IRIS
    FE -.-> API
    FE -.-> COMMS

    COMMS --- COREDB
    PN --- COREDB
    HORUS --- COREDB
    API --- COREDB
```

## 2. The shared contract

Queue names, topic names, event names and message schemas are not written by hand in each service. They are generated into a shared library that each service imports.

| Language | Library | Version in use | Evidence |
|---|---|---|---|
| Go | `message-libs-go` | v0.0.362, vendored in `communications` | `communications/go.mod:L22` |
| PHP | `message-libs-php`, `eventkit-php` | v1.0.135, 1.3.0 | `api/composer.json:L49-L50` |
| TypeScript | `@glofoxinc/eventkit` | 1.1.5 | `horus/package.json:L23` |
| Java | None. `automations` defines event names as constants | — | `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendSMSCommand.java:L13` |

The vendored Go copy is the best single source for "who talks to whom", because it lists consumers and publishers for services whose code was not provided. A consumer or publisher defined in the library shows that the contract exists; it does not prove that a running service uses it.

The source of the generated library (called "message-inventory" in file headers) is not among the provided repositories.

## 3. Topics

| Topic | Carries | Publishers found in code | Evidence |
|---|---|---|---|
| `glofox-communications-commands-topic-<env>` | Send commands and consent commands | `communications`, `automations`, `api`; `users` per contract | `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/SendSMSV1Json.go:L18-L22`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java:L98-L101` |
| `glofox-events-topic-<env>` | Platform-wide domain events, including push and consent events | `communications`, `push-notifications`, `api`, `horus` | `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/push_notifications_mobile_notification_initiated.go:L18-L22`, `horus/.circleci/deployment-config/horus/platform.tfvars:L24-L27` |
| `glofox-communications-webhooks-topic-<env>` | Provider events normalised by `communications` | `communications` | `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/CommunicationsWebhookEventV1Json.go:L18-L22` |
| `glofox-push-notifications-device-registration-events-topic-<env>` | Device registration changes | `push-notifications` | `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/push_notifications_registered_devices_updated.go:L18-L22` |

Subscriptions and filter policies between topics and queues are infrastructure and were not provided. The only definition in the repositories is a local-development script: `communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L55-L117`.

## 4. Queues

| Queue | Consumer | Events | Evidence |
|---|---|---|---|
| `communications-send-email-<env>` | `communications` | `SendEmailV1`, `SEND_EMAIL_FROM_TEMPLATE` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_email.go:L24-L47` |
| `communications-send-email-priority-<env>` | `communications` | `SendEmailV1` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_email_priority.go:L24-L47` |
| `communications-send-email-to-address-<env>` | `communications` | `SEND_EMAIL_TO_ADDRESS` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_email_to_address.go:L24-L47` |
| `communications-new-member-added-<env>` | `communications` | `NEW_MEMBER_ADDED` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_new_member_added.go:L24-L47` |
| `communications-send-sms-<env>` | `communications` | `SendSMSV1` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communicationsSendSMSV1.go:L24` |
| `communications-send-push-<env>` | `communications` | `SEND_PUSH` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_push.go:L24-L47` |
| `communications-send-whatsapp-<env>` | `communications` | `SEND_WHATSAPP` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_whatsapp.go:L24-L47` |
| `communications-update-location-consent-<env>` | `communications` | `PERFORM_LOCATION_CONSENT_UPDATE` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications_update_location_consent.go:L24-L47` |
| `communications-webhooks-<env>` | `communications-reports` | `CommunicationsWebhookEventV1` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/communications-reportsCommunicationsWebhookEventV1.go:L24` |
| `push_notifications-<env>` | `push-notifications` | `MOBILE_NOTIFICATION_INITIATED` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/push_notifications_push_notifications.go:L24-L47` |
| `api-<env>` | `api` | `UpdateUserConsentCommandV1` among others | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/coreapiUpdateUserConsentCommandV1.go:L24` |
| `notifier-pusher-<env>` | `notifier-pusher` (not provided) | Dozens of booking, membership and access events, plus `SMS_TRIGGERED`, `MOBILE_NOTIFICATION_INITIATED`, `NEW_MEMBER_ADDED` | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/notifier_pusher_notifier_pusher.go:L79-L114` |
| `users-standard-<env>` | `users` (not provided) | `REGISTERED_DEVICES_UPDATED` among others | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/users_standard.go:L27-L50` |
| `crm-integrations-consent-<env>` | `external-crm-integrations` (not provided) | Consent events | `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/external-crm-integrationsConsentV1.go:L24` |
| Nine `automations` queues | `automations` | Triggers, actions, campaign messages, instant actions and others | `automations/src/main/resources/application.properties:L94-L102` |

## 5. Commands and events

| Name | Kind | Published by | Consumed by | Payload identifies recipient by |
|---|---|---|---|---|
| `SendEmailV1` | Command | `communications` API, `automations`, `api` | `communications` | `user_id`, `location_id` |
| `SEND_EMAIL_TO_ADDRESS` | Command | `api` | `communications` | Raw email address |
| `SEND_EMAIL_FROM_TEMPLATE` | Command | `users` (contract only) | `communications` | `user_id`, template identifier |
| `NEW_MEMBER_ADDED` | Event | `users` (contract only) | `communications`, `notifier-pusher` (contract only) | `user_id` |
| `SendSMSV1` | Command | `communications` API, `automations` | `communications` | `user_id`, `location_id`, `request_id` |
| `SMS_TRIGGERED` | Event | `horus` | `notifier-pusher` (contract only) | **Phone numbers** and message body |
| `SEND_PUSH` | Command | `automations` | `communications` | `user_id`, `location_id` |
| `MOBILE_NOTIFICATION_INITIATED` | Event | `communications`, `push-notifications`, `api` | `push-notifications`; `notifier-pusher` (contract only) | **Device tokens**, user IDs |
| `REGISTERED_DEVICES_UPDATED` | Event | `push-notifications` | `users` (contract only) | `user_id`, device |
| `SEND_WHATSAPP` | Command | `communications` API, `automations` | `communications` | `user_id`, `location_id` |
| `PERFORM_LOCATION_CONSENT_UPDATE` | Command | `communications` | `communications` | `location_id`, `schema_id` |
| `UpdateUserConsentCommandV1` | Command | `communications` | `api` | `user_id`, channels |
| `CONSENT_UPDATED` | Event | `api` | `external-crm-integrations` (contract only) | `user_id` |
| `CommunicationsWebhookEventV1` | Event | `communications` | `communications-reports` | Provider event with context data |

Evidence for publishers inside the provided repositories: `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendEmailCommand.java:L16`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendSMSCommand.java:L13`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendPushCommand.java:L11`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendWhatsAppCommand.java:L19`, `api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L43-L75`, `api/app/Glofox/Domain/Communications/Services/SendEmailToAddressPublisher.php:L29-L55`, `api/app/Glofox/Domain/Notifications/Services/NotificationsPublisher.php:L19-L23`, `api/app/Glofox/Domain/AsyncEvents/Events/ConsentUpdatedEvent.php:L9-L13`, `api/app/Glofox/Domain/Users/Services/Consent/MemberConsentPublisher.php:L21-L26`, `horus/app/src/messages/types/smsEventBuilder.ts:L11-L33`, `communications/cmd/communications/internal/usecases/consent/publisher.go:L12-L56`.

Two design styles coexist. The newer commands identify the recipient by ID and let `communications` look up contact details and consent. The older events (`SMS_TRIGGERED`, `MOBILE_NOTIFICATION_INITIATED`) carry phone numbers or device tokens, so contact data travels through the event bus and the consent decision has already been made by the publisher.

## 6. Synchronous HTTP calls

| Caller | Callee | Endpoint or purpose | Evidence |
|---|---|---|---|
| `communications` | Core API | Member and staff lookup; consent update | `communications/cmd/communications/internal/member/client.go:L25-L35` |
| `communications` | Core API | Location lookup; toggle SMS feature | `communications/cmd/communications/internal/location/client_impl.go:L144-L188` |
| `communications` | Core API | Member interactions | `communications/cmd/communications/internal/interaction/client.go:L18` |
| `communications` | Core API | Dictionary words for SMS suffixes | `communications/cmd/communications/internal/dictionary/client.go:L29-L40` |
| `communications` | GymSales | Templates, status, outbound messages, conversations | `communications/cmd/communications/internal/gymsales/client.go:L22-L28` |
| `communications` | Iris | Feature flags | `communications/cmd/communications/main.go:L191-L192` |
| `communications` | Twilio, SendGrid, BeeFree, Azure OpenAI, Slack | See [09](09-provider-integrations.md) |  |
| `communications-reports` | Analytics service | Headquarters-level email insights | `communications/cmd/communications-reports/internal/analytics/client.go:L15-L16` |
| `push-notifications` | Core API | User and device lookup | `communications/cmd/push-notifications/main.go:L149` |
| `automations` | `communications` internal API | `GET v1/users/{userId}/consent-status` | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiCommunicationsClient.java:L59-L72` |
| `automations` | Core API and about ten other internal services | Member, membership, booking, payment and audience data | `automations/src/main/resources/application.properties:L107-L156` |
| `api` | `communications` internal API | Upload attachment, moderate message, update consents, read and create location schema | `api/app/Glofox/Domain/Communications/Services/CommunicationsClient.php:L27-L32` |
| `api` | `push-notifications` | Health and delivery status range | `api/app/Glofox/Infrastructure/PushNotifications/PushNotificationsHttpClientNew.php:L40-L62` |
| `horus` | `communications` internal API | Bulk consent status; SMS configuration; latest-message upsert | `horus/app/src/common/http/communicationsHttpClient.ts:L73`, `horus/app/src/common/http/communicationsHttpClient.ts:L127`, `horus/app/src/common/http/communicationsHttpClient.ts:L169` |
| `gopkg` (`desk`) | `communications` internal API | Create and delete SMS configuration, regulatory bundles, toll-free verification | `gopkg/cmd/desk/interfaces/internal_services/communications_service.go:L38-L40` |
| `gopkg` (`desk`) | `horus` | SMS credit balance, bundles, top-ups | `gopkg/pkg/clients/sms/sms-config.go:L56-L162` |

The call graph has a cycle: the Core API calls `communications` to resolve consent, and `communications` calls the Core API to read the member whose consent it is resolving. Each service is therefore unavailable for consent writes when the other is down.

## 7. Shared databases

| Database | Services with a direct connection | Evidence |
|---|---|---|
| Core DB | `api`, `communications`, `push-notifications`, `horus`, `automations` (read models), `gopkg` | `communications/cmd/communications/main.go:L139`, `communications/cmd/push-notifications/main.go:L87`, `horus/config/default.js:L10-L27` |
| Desk DB | `gopkg` (`desk`), `communications` | `communications/cmd/communications/main.go:L147`, `communications/cmd/communications/main.go:L214-L215` |
| Communications DB | `communications` only | `communications/cmd/communications/main.go:L143` |

Collections written by more than one service: `message_credits`, `message_credit_audits`, `message_transactions`, `message_reports`, `message_configs` (`communications` and Horus); `push_notifications` (`communications` and `push-notifications`); `users.consent` (Core API on behalf of everyone). Details in [11](11-data-storage-and-models.md).

## 8. Shared secrets and conventions

| Shared item | Between | Evidence |
|---|---|---|
| JWT signing key (HMAC, so each validating service holds the same key) | Services that accept user tokens | `communications/pkg/jwt/jwt.go:L141`, `communications/cmd/communications/config/config.yaml:L1-L11` |
| Internal API key for `communications` | `api`, `automations`, `horus`, `gopkg` | `automations/src/main/resources/application.properties:L175-L176` |
| Core API key | `communications`, `push-notifications` | `communications/cmd/communications/config/config.yaml:L50-L52` |
| Unsubscribe salt | `communications`, `automations` | `automations/src/main/resources/application.properties:L128`, `communications/cmd/communications/main.go:L198-L201` |
| Encryption password and salt for personal data in email context | `automations`, `communications-reports` | `automations/src/main/resources/application.properties:L163-L164` |
| `context_data` keys (origin, entity IDs, environment) | `automations`, `communications`, `communications-reports` | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/ContextDataGenerator.java:L28-L66`, `communications/cmd/communications/internal/usecases/webhook/event.go:L29-L45` |

The last row is an implicit contract. Email insights only work when `automations` writes `origin` and `environment` exactly as `communications` expects them (`communications/cmd/communications/internal/usecases/webhook/service.go:L106-L115`). It is not part of the generated contract library.

## 9. Services referenced but not provided

| Service | Evidence of existence | Why it matters |
|---|---|---|
| `notifier-pusher` (and `notifier-pusher-triage`) | Consumer definitions in the contract library; a code comment in Horus | Likely source of event-driven transactional notifications, and the consumer of the Horus SMS path. See [17 §1](17-unknowns-and-gaps.md) |
| `users` | Publisher and consumer definitions | Owns device registration writes and two email triggers |
| GymSales | HTTP client | Entire WhatsApp provider side |
| Iris | HTTP client | Feature-flag values that change behaviour per location |
| Analytics service | HTTP client | Headquarters email insights |
| `external-crm-integrations` | Consumer definition | Downstream user of consent events |
| Front ends: dashboard, member app, web portal, Desk UI | Routes that serve them | Who calls which API, and with what payloads |
| Infrastructure definitions | Variable files reference modules that are not here | Subscriptions, filter policies, redrive, scaling |
| The contract generator ("message-inventory") | File headers in the library | The authoritative list of events and owners |

## 10. What changes ripple where

| If you change… | You must also check… |
|---|---|
| A command schema in the contract library | Every publisher: `automations` (hand-written JSON, not the library), `api`, `communications` API, `users` |
| The consent endpoint in the Core API | `communications` unsubscribe, inbound SMS and WhatsApp handlers, `automations` unsubscribe |
| `message_configs` or credit collections | Horus and `gopkg` Desk read and write them too |
| `context_data` keys in `automations` | `communications` webhook filter and `communications-reports` storage |
| The push event payload | `communications`, `push-notifications` legacy endpoints, `api`, and the unknown `notifier-pusher` |
| Twilio inbound or status URLs | Per-location Twilio resources (bulk script), Horus and Core API legacy receivers |
