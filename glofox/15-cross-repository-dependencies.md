# 15 — Cross-repository dependencies

Confidence for this document: CONFIRMED for code in the analysed repositories. Anything about a service whose repository was not provided is labelled.

**Update of 18 December 2026.** Eight repositories were added to the first five: `users`, `auth-v2`, `member-aggregate` (with `audiences`), `glofox` (which holds `notifier-pusher` and the login service) and four infrastructure and gateway repositories. The WhatsApp path of GymSales was read from a separate clone. Services that this document called "not provided" or "contract only" are now described from their own code: the map, the tables and section 9 are updated, and the new documents [24](24-messaging-infrastructure-and-alerting.md) to [28](28-gymsales-side-of-whatsapp.md) hold the detail.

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
        USERS["users<br/>Go, added 18 Dec"]
        AUTHV2["auth-v2<br/>Go, added 18 Dec"]
        NP["notifier-pusher<br/>TypeScript, added 18 Dec"]
        MA["member-aggregate, audiences<br/>Go, added 18 Dec"]
    end
    subgraph partly["Another product, one path read"]
        GS["GymSales<br/>WhatsApp path"]
    end
    subgraph missing["Referenced but not provided"]
        IRIS["Iris flag service"]
        AN["analytics service"]
        CRM["external-crm-integrations"]
        PP["php-parity, bulk-updates"]
        FE["dashboard, member app,<br/>Desk front end"]
    end
    EXT["Twilio, mailing-list provider,<br/>partner webhooks"]
    CMD(["commands topic"])
    EVT(["events topic"])
    WHT(["webhooks topic"])
    DRT(["device-registration topic"])
    COREDB[("Core DB")]

    AUTO -- "SendEmailV1, SendSMSV1,<br/>SEND_PUSH, SEND_WHATSAPP" --> CMD
    API -- "SendEmailV1,<br/>SEND_EMAIL_TO_ADDRESS" --> CMD
    USERS -- "SEND_EMAIL_FROM_TEMPLATE" --> CMD
    AUTHV2 -- "SendEmailV1" --> CMD
    COMMS -- "own API fan-out,<br/>consent commands" --> CMD
    CMD --> COMMS
    CMD -- "UpdateUserConsentCommandV1" --> API
    COMMS -- "MOBILE_NOTIFICATION_INITIATED" --> EVT
    API -- "MOBILE_NOTIFICATION_INITIATED,<br/>CONSENT_UPDATED, NEW_MEMBER_ADDED" --> EVT
    USERS -- "NEW_MEMBER_ADDED,<br/>CONSENT_UPDATED" --> EVT
    HORUS -- "SMS_TRIGGERED" --> EVT
    PN -- "MOBILE_NOTIFICATION_INITIATED" --> EVT
    EVT --> PN
    EVT -- "NEW_MEMBER_ADDED" --> COMMS
    EVT --> NP
    EVT -.-> CRM
    COMMS -- "CommunicationsWebhookEventV1" --> WHT --> REP
    PN -- "REGISTERED_DEVICES_UPDATED" --> DRT --> USERS

    AUTO -- "HTTP consent-status" --> COMMS
    AUTO -- "HTTP recipients" --> MA
    API -- "HTTP consents, schemas,<br/>moderation, attachments" --> COMMS
    USERS -- "HTTP schema, consents" --> COMMS
    HORUS -- "HTTP consent, config,<br/>latest message" --> COMMS
    NP -- "HTTP SMS configuration" --> COMMS
    NP -- "HTTP failure report" --> HORUS
    NP -- "HTTP consent" --> API
    NP -- "member sync" --> GS
    NP --> EXT
    DESK -- "HTTP SMS configuration" --> COMMS
    DESK -- "HTTP credits, bundles" --> HORUS
    COMMS -- "HTTP members, locations,<br/>interactions, dictionary" --> API
    PN -- "HTTP users" --> API
    REP -. "HTTP HQ insights" .-> AN
    COMMS -- "HTTP WhatsApp" --> GS
    GS -- "HTTP inbound reply" --> COMMS
    GS --> EXT
    COMMS -. "HTTP flags" .-> IRIS
    FE -.-> API
    FE -.-> COMMS

    COMMS --- COREDB
    PN --- COREDB
    HORUS --- COREDB
    API --- COREDB
    USERS --- COREDB
    NP --- COREDB
```

Solid lines are links read in code on both ends, or in code on one end and in the infrastructure definition. Dotted lines lead to something whose source was not provided. `php-parity` and `bulk-updates` have no line because the only evidence for them is a route table and a service list ([25](25-gateway-routing-and-exposure.md), [17](17-unknowns-and-gaps.md) gap §21). Clients reach every service through two gateway layers that are not drawn here; see [25](25-gateway-routing-and-exposure.md).

## 2. The shared contract

Queue names, topic names, event names and message schemas are not written by hand in each service. They are generated into a shared library that each service imports.

| Language | Library | Version in use | Evidence |
|---|---|---|---|
| Go | `message-libs-go` | v0.0.362, vendored in `communications` | `communications/go.mod:L22` |
| Go (18 Dec) | `message-libs-go` | v0.0.381 in `users`, v0.0.299 in `auth-v2`, v0.0.222 in `member-aggregate` | `users/go.mod:L15`, `auth-v2/go.mod:L13`, `member-aggregate/go.mod:L14` |
| TypeScript (18 Dec) | `@glofoxinc/eventkit`, `@glofoxinc/domain-events` | ^1.2.1 and ^1.0.55 in `notifier-pusher` | `glofox/packages/notifier-pusher/package.json:L31-L32` |
| PHP | `message-libs-php`, `eventkit-php` | v1.0.135, 1.3.0 | `api/composer.json:L49-L50` |
| TypeScript | `@glofoxinc/eventkit` | 1.1.5 | `horus/package.json:L23` |
| Java | None. `automations` defines event names as constants | — | `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendSMSCommand.java:L13` |

The vendored Go copy is a good single source for "who talks to whom", because it lists consumers and publishers for services whose code was not provided. Since 18 December the infrastructure definition in `gf-app-infra` is the stronger source for which queue is subscribed to which topic ([24](24-messaging-infrastructure-and-alerting.md)). A consumer or publisher defined in the library shows that the contract exists; it does not prove that a running service uses it.

The source of the generated library (called "message-inventory" in file headers) is not among the provided repositories.

Four Go services use four different versions of the library. That is normal for a generated contract, and it means a schema change reaches each service only when that service updates its copy.

## 3. Topics

| Topic | Carries | Publishers found in code | Evidence |
|---|---|---|---|
| `glofox-communications-commands-topic-<env>` | Send commands and consent commands | `communications`, `automations`, `api`, `users` (password reset), `auth-v2` (codes and password-changed notice) | `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/SendSMSV1Json.go:L18-L22`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java:L98-L101`, `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L215-L242`, `auth-v2/cmd/auth-v2/infra/publisher/email_publisher.go:L21-L36` |
| `glofox-events-topic-<env>` | Platform-wide domain events, including push and consent events | `communications`, `push-notifications`, `api`, `horus`, `users` | `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/push_notifications_mobile_notification_initiated.go:L18-L22`, `horus/.circleci/deployment-config/horus/platform.tfvars:L24-L27` |
| `glofox-communications-webhooks-topic-<env>` | Provider events normalised by `communications` | `communications` | `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/CommunicationsWebhookEventV1Json.go:L18-L22` |
| `glofox-push-notifications-device-registration-events-topic-<env>` | Device registration changes | `push-notifications` | `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/push_notifications_registered_devices_updated.go:L18-L22` |
| `notifier-pusher-triage` topic (18 Dec) | Events re-published by the triage runtime with an integration label | `notifier-pusher` | `glofox/packages/notifier-pusher/src/Domain/Task/TriageIntegrationForwarder.ts:L40-L57`, `gf-app-infra/modules.tf:L596-L751` |

Subscriptions and filter policies between topics and queues are defined in `gf-app-infra`, read on 18 December 2026, and described in [24](24-messaging-infrastructure-and-alerting.md). Who may publish to a topic is set inside a shared topic module that was not provided. The first version of this document had only a local-development script to go on: `communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L55-L117`.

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
| `notifier-pusher-<env>` | `notifier-pusher`, triage runtime (analysed 18 Dec) | 58 event names from eight topics, among them `SMS_TRIGGERED`, `MOBILE_NOTIFICATION_INITIATED`, `NEW_MEMBER_ADDED`, `CONSENT_UPDATED` | `gf-app-infra/modules.tf:L641-L654`, `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/notifier_pusher_notifier_pusher.go:L79-L114` |
| Eleven queues behind the triage topic, one per `notifier-pusher` runtime or integration (18 Dec) | `notifier-pusher` runtimes: default, Twilio, Mailchimp, Intercom and others | The events triage labelled for them | `gf-app-infra/modules.tf:L596-L751`; [26](26-notifier-pusher-and-horus-sms.md), section C |
| `users-standard-<env>` | `users`, standard consumer (analysed 18 Dec) | `REGISTERED_DEVICES_UPDATED` and four other events | `gf-app-infra/modules.tf:L1375-L1386`, `users/cmd/users/main.go:L125-L147`, `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/users_standard.go:L27-L50` |
| `crm-integrations-consent-<env>` | `external-crm-integrations` (not provided) | `CONSENT_UPDATED`. The queue is defined in the infrastructure | `gf-app-infra/modules.tf:L2414-L2427`, `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/external-crm-integrationsConsentV1.go:L24` |
| `electronic-agreements-<env>` (18 Dec, second pass) | Agreements service in `gopkg` | A provider webhook event, `MEMBERSHIP_BOUGHT`, `NEW_MEMBER_ADDED`, membership expired and cancelled | `gf-app-infra/modules.tf:L959-L975`, `gopkg/cmd/electronic-agreements/usecases/events/glofox/event_handler.go:L63-L68`; [33](33-forms-deep-dive.md), section B.1 |
| `live-class-link-<env>` (18 Dec, second pass) | Live class link service (not provided) | Ten class and booking events from three topics | `gf-app-infra/modules.tf:L892-L905`; [32](32-video-deep-dive.md), section B.2 |
| Three more `crm-integrations` queues and a `ghl` queue (18 Dec, second pass) | Not provided | Users, memberships and visits from third-party CRM products; webhooks of a GoHighLevel integration | `gf-app-infra/modules.tf:L2374-L2446`, `gf-app-infra/modules.tf:L3257-L3276`; [33](33-forms-deep-dive.md), section B.7 |
| Nine `automations` queues | `automations` | Triggers, actions, campaign messages, instant actions and others | `automations/src/main/resources/application.properties:L94-L102` |

`automations` also has nine queues of its own for internal events: triggers, actions, campaign messages, campaign actions, enterprise campaigns, instant actions, event triggers and two single-purpose queues. It writes to them directly, without a topic: `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/events/SQSPublisher.java:L111-L128`, `automations/src/main/resources/application.properties:L94-L102`. See [23](23-automations-send-decisions.md).

## 5. Commands and events

| Name | Kind | Published by | Consumed by | Payload identifies recipient by |
|---|---|---|---|---|
| `SendEmailV1` | Command | `communications` API, `automations`, `api`, `auth-v2` | `communications` | `user_id`, `location_id` |
| `SEND_EMAIL_TO_ADDRESS` | Command | `api` | `communications` | Raw email address |
| `SEND_EMAIL_FROM_TEMPLATE` | Command | `users`, for the password-reset email | `communications` | `user_id`, template identifier. The variables carry the reset link |
| `NEW_MEMBER_ADDED` | Event | `users`, `api` | `communications` (welcome email), `notifier-pusher` (mailing list, GymSales sync, partner webhooks) | The member record |
| `SendSMSV1` | Command | `communications` API, `automations` | `communications` | `user_id`, `location_id`, `request_id` |
| `SMS_TRIGGERED` | Event | `horus` | `notifier-pusher`: triage, then the Twilio runtime, which sends the SMS | **Phone numbers** and message body |
| `SEND_PUSH` | Command | `automations` | `communications` | `user_id`, `location_id` |
| `MOBILE_NOTIFICATION_INITIATED` | Event | `communications`, `push-notifications`, `api` | `push-notifications`, which sends the push; `notifier-pusher`, which only forwards it to partners that subscribed | **Device tokens**, user IDs |
| `REGISTERED_DEVICES_UPDATED` | Event | `push-notifications` | `users`, standard consumer | `user_id`, device |
| `SEND_WHATSAPP` | Command | `communications` API, `automations` | `communications` | `user_id`, `location_id` |
| `PERFORM_LOCATION_CONSENT_UPDATE` | Command | `communications` | `communications` | `location_id`, `schema_id` |
| `UpdateUserConsentCommandV1` | Command | `communications` | `api` | `user_id`, channels |
| `CONSENT_UPDATED` | Event | `api`, `users` (new registration, email, SMS and push only) | `notifier-pusher` (GymSales sync, partner webhooks); `external-crm-integrations` (not provided) | `user_id` |
| Integration updated (18 Dec) | Event | `api`, when mailing-list settings are saved | `notifier-pusher`, Mailchimp runtime | Location identifier |
| `CommunicationsWebhookEventV1` | Event | `communications` | `communications-reports` | Provider event with context data |
| Agreement state changed (18 Dec, second pass) | Event | Agreements service in `gopkg` | Core API, through an HTTP subscription; it sends the "agreement signed" email | Member, location and agreement identifiers |
| Two cancellation-request commands (18 Dec, second pass) | Command | Not found in the analysed repositories | `automations`, which emails the member with the location in copy | Member and location identifiers, the reason the member gave |
| Booking finished (18 Dec, second pass) | Event | `api` | Live class link service (not provided); `notifier-pusher`, which passes the join link to a booking partner | Member and class identifiers, **the member's join link** for an online class |

Evidence added on 18 December for the rows that changed: `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L71-L94`, `users/cmd/users/internal/notifications/internal/mapper/consent.go:L12-L24`, `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48`, `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L65-L130`, `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L820-L833`, `users/cmd/users/internal/device/internal/handler/handler.go:L26-L55`, `api/app/Glofox/Domain/Integrations/Http/IntegrationsController.php:L39-L62`, `api/app/Controller/UsersController.php:L4089-L4095`.

Evidence for the rows added in the second pass of 18 December: `gopkg/cmd/electronic-agreements/interfaces/notifications.go:L39-L66`, `gf-app-infra/modules.tf:L1012-L1020`, `gf-app-infra/modules.tf:L1596-L1609`, `api/app/Glofox/Domain/Bookings/Events/Listeners/UpdateReservationStatus.php:L93-L107`, `glofox/packages/notifier-pusher/src/Domain/Task/GympassBookingConfirm.ts:L69-L79`. See [32](32-video-deep-dive.md), section B.1.

Evidence for publishers inside the provided repositories: `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendEmailCommand.java:L16`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendSMSCommand.java:L13`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendPushCommand.java:L11`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/commands/SendWhatsAppCommand.java:L19`, `api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L43-L75`, `api/app/Glofox/Domain/Communications/Services/SendEmailToAddressPublisher.php:L29-L55`, `api/app/Glofox/Domain/Notifications/Services/NotificationsPublisher.php:L19-L23`, `api/app/Glofox/Domain/AsyncEvents/Events/ConsentUpdatedEvent.php:L9-L13`, `api/app/Glofox/Domain/Users/Services/Consent/MemberConsentPublisher.php:L21-L26`, `horus/app/src/messages/types/smsEventBuilder.ts:L11-L33`, `communications/cmd/communications/internal/usecases/consent/publisher.go:L12-L56`.

Two design styles coexist. The newer commands identify the recipient by ID and let `communications` look up contact details and consent. The older events (`SMS_TRIGGERED`, `MOBILE_NOTIFICATION_INITIATED`) carry phone numbers or device tokens, so contact data travels through the event bus and the consent decision has already been made by the publisher.

## 6. Synchronous HTTP calls

| Caller | Callee | Endpoint or purpose | Evidence |
|---|---|---|---|
| `communications` | Core API | Member and staff lookup; consent update | `communications/cmd/communications/internal/member/client.go:L25-L35` |
| `automations` | `member-aggregate` (analysed 18 Dec) | Recipient lists for campaigns and for twelve workflow target types | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiMemberAggregateClient.java:L38-L68`, `member-aggregate/cmd/member-aggregate/api/users.go:L98-L107` |
| `member-aggregate` (18 Dec) | `audiences` service; an analytics query engine | Reads the audience's filters, then queries a copy of member data | `member-aggregate/cmd/member-aggregate/usecase/users_finder.go:L45-L75`, `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L1414-L1445` |
| `users` (18 Dec) | `communications` internal API | Read the location's consent schema; create and update a member's consents | `users/cmd/users/internal/consent/internal/locationschema/communications_client.go:L82-L98`, `users/cmd/users/internal/consent/internal/locationschema/communications_client.go:L100-L118` |
| `notifier-pusher` (18 Dec) | `communications` internal API | SMS configuration of a location, including Twilio credentials | `glofox/packages/notifier-pusher/src/Infra/Http/CommunicationsHttpClient.ts:L14-L28` |
| `notifier-pusher` (18 Dec) | `horus` | Report a failed Twilio call so that credits are refunded | `glofox/packages/notifier-pusher/src/Infra/Http/HorusMessageFailureHttpClient.ts:L14-L32` |
| `notifier-pusher` (18 Dec) | Core API | Set a member's email consent in the mailing-list bulk sync | `glofox/packages/notifier-pusher/src/Infra/Http/MemberConsentHttpClient.ts:L14-L29` |
| `notifier-pusher` (18 Dec) | GymSales | Member sync, signed with a per-partner salt | `glofox/packages/notifier-pusher/src/Infra/Http/GymSalesHttpClient.ts:L17-L40` |
| `notifier-pusher` (18 Dec) | Twilio Notify, the mailing-list provider, partner webhook addresses | See [26](26-notifier-pusher-and-horus-sms.md) |  |
| Login service in `glofox` (18 Dec) | `auth-v2` internal API | Send a sign-in code, validate it, send the password-changed notice | `glofox/packages/auth/src/Infra/Http/AuthV2Client.ts:L43-L45` |
| GymSales (18 Dec) | `communications` | Inbound WhatsApp replies, signed. Delivery statuses behind a switch, to an address with no receiving route at the analysed commit | `gymsales/app/lib/integrations/glofox/inbound_messages_client.rb:L22-L36`, `gymsales/app/lib/integrations/glofox/whatsapp_status_client.rb:L24-L47` |
| GymSales (18 Dec) | Twilio | WhatsApp send and status callbacks | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L95-L96` |
| Mailing-list provider (18 Dec) | Core API | Subscribe and unsubscribe webhook, which sets email consent | `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L24-L77` |
| `communications` | Core API | Location lookup; toggle SMS feature | `communications/cmd/communications/internal/location/client_impl.go:L144-L188` |
| `communications` | Core API | Member interactions | `communications/cmd/communications/internal/interaction/client.go:L18` |
| `communications` | Core API | Dictionary words for SMS suffixes | `communications/cmd/communications/internal/dictionary/client.go:L29-L40` |
| `communications` | GymSales | Templates, status, outbound messages, conversations. The receiving side is described in [28](28-gymsales-side-of-whatsapp.md) | `communications/cmd/communications/internal/gymsales/client.go:L22-L28`, `gymsales/config/routes.rb:L182-L193` |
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
| `automations` (18 Dec, second pass) | Task-management service (not provided) | Create a task for staff | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiTaskManagementClient.java:L50-L72` |
| `api` (18 Dec, second pass) | Agreements service in `gopkg` | Documents, agreements, the address a member signs at | `api/app/Glofox/Infrastructure/ElectronicAgreements/ElectronicAgreementsHttpClient.php:L418-L421`, `gopkg/cmd/electronic-agreements/usecases/agreement.go:L104-L127` |
| Agreements service (18 Dec, second pass) | Document provider | Create and send a document with the provider's emails off | `gopkg/cmd/electronic-agreements/drivers/document/pandadoc/document.go:L287-L296` |
| Document provider (18 Dec, second pass) | Webhook listener in `gopkg`, then a topic and the agreements queue | Signing events. The listener does not check them; the agreements service does | `gopkg/cmd/webhooks/usecases/listener.go:L62-L97`, `gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L96-L126` |
| `api` (18 Dec, second pass) | `live-stream-installer` in `gopkg` | Create the online room when a location is created | `api/app/Glofox/Domain/Branches/UseCase/InstallGlofoxDigital.php:L23-L31`, `gopkg/cmd/live-stream-installer/usecases/install.go:L39-L41` |
| `notifier-pusher` and `api` (18 Dec, second pass) | Two support tools for studio staff | Staff and location records; no member records | `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L16-L40`, `api/app/Glofox/Domain/Clients/Legacy/LegacyCreateClientHandler.php:L453-L459` |

The call graph has a cycle: the Core API calls `communications` to resolve consent, and `communications` calls the Core API to read the member whose consent it is resolving. Each service is therefore unavailable for consent writes when the other is down.

## 7. Shared databases

| Database | Services with a direct connection | Evidence |
|---|---|---|
| Core DB | `api`, `communications`, `push-notifications`, `horus`, `automations` (read models), `gopkg`; added 18 December: `users` and `notifier-pusher` | `communications/cmd/communications/main.go:L139`, `communications/cmd/push-notifications/main.go:L87`, `horus/config/default.js:L10-L27`, `users/cmd/users/internal/device/internal/repository/repository.go:L40-L71`, `glofox/packages/notifier-pusher/src/Infra/MongoDB/MongoDBBranchRepository.ts:L49-L68` |
| A copy of member data for audiences (18 Dec) | `member-aggregate`, read only, through an analytics query engine. What writes the copy is not in the analysed repositories | `member-aggregate/cmd/member-aggregate/config/trino.go:L3-L17` |
| Desk DB | `gopkg` (`desk`), `communications` | `communications/cmd/communications/main.go:L147`, `communications/cmd/communications/main.go:L214-L215` |
| Communications DB | `communications` only | `communications/cmd/communications/main.go:L143` |

Collections written by more than one service: `message_credits`, `message_credit_audits`, `message_transactions`, `message_reports`, `message_configs` (`communications` and Horus); `push_notifications` (`communications` and `push-notifications`); `users.consent` (Core API on behalf of everyone). Added 18 December: the member record is also written by the `users` service (device, phone number in international format, password-reset token), and the mailing-list settings on the location record are written by the Core API and by `notifier-pusher` (signing secret). Details in [11](11-data-storage-and-models.md).

## 8. Shared secrets and conventions

| Shared item | Between | Evidence |
|---|---|---|
| JWT signing key (HMAC, so each validating service holds the same key) | Services that accept user tokens | `communications/pkg/jwt/jwt.go:L141`, `communications/cmd/communications/config/config.yaml:L1-L11` |
| Internal API key for `communications` | `api`, `automations`, `horus`, `gopkg`; added 18 December: `users` and `notifier-pusher` | `automations/src/main/resources/application.properties:L175-L176`, `users/.circleci/deployment-config/users/platform.tfvars:L113`, `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L89-L90` |
| Horus API key (18 Dec) | `notifier-pusher` presents it to Horus | `glofox/packages/notifier-pusher/src/Infra/Http/HorusMessageFailureHttpClient.ts:L14-L32` |
| HMAC secret for inbound WhatsApp and statuses (18 Dec) | GymSales and `communications` | `gymsales/app/lib/integrations/glofox/request_signature.rb:L7-L9`, `communications/pkg/http/middleware/hmac.go:L29-L70` |
| Bearer token of the GymSales partner API (18 Dec) | `communications` and GymSales | `gymsales/app/controllers/concerns/bearer_token_authentication.rb:L10-L33` |
| Signature salt per partner (18 Dec) | `notifier-pusher` and each partner, GymSales included | `glofox/packages/notifier-pusher/src/Infra/Http/GymSalesHttpClient.ts:L17-L40` |
| Mailing-list webhook secrets (18 Dec) | `notifier-pusher`, the Core API and the mailing-list provider | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpWebhookCreate.ts:L97-L109`, `api/app/Glofox/Domain/Webhooks/Http/Requests/MailchimpWebhookRequest.php:L38-L82` |
| Origin header value (18 Dec) | The front door and the routing gateways | [25](25-gateway-routing-and-exposure.md), section D |
| Core API key | `communications`, `push-notifications` | `communications/cmd/communications/config/config.yaml:L50-L52` |
| Unsubscribe salt | `communications`, `automations` | `automations/src/main/resources/application.properties:L128`, `communications/cmd/communications/main.go:L198-L201` |
| Encryption password and salt for personal data in email context | `automations`, `communications-reports` | `automations/src/main/resources/application.properties:L163-L164` |
| `context_data` keys (origin, entity IDs, environment) | `automations`, `communications`, `communications-reports` | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/ContextDataGenerator.java:L28-L66`, `communications/cmd/communications/internal/usecases/webhook/event.go:L29-L45` |

The last row is an implicit contract. Email insights only work when `automations` writes `origin` and `environment` exactly as `communications` expects them (`communications/cmd/communications/internal/usecases/webhook/service.go:L106-L115`). It is not part of the generated contract library.

## 9. Services referenced but not provided

Status on 18 December 2026. The heading is kept from the first version; five of the original ten rows are now answered.

| Service | Status | Where it is described, or why it still matters |
|---|---|---|
| `notifier-pusher` (and its triage) | **Analysed** | [26](26-notifier-pusher-and-horus-sms.md). It is not the source of transactional notifications; it is the sender on the Horus SMS path and the link to partners and a mailing list |
| `member-aggregate` and `audiences` | **Analysed** | [27](27-users-auth-and-audience-services.md), section D. The data pipeline that fills its member copy is still not provided ([17](17-unknowns-and-gaps.md) gap §20) |
| `users` | **Analysed** | [27](27-users-auth-and-audience-services.md), section B |
| `auth-v2` | **Analysed**; not known to the first version | [27](27-users-auth-and-audience-services.md), section C |
| GymSales | **WhatsApp path read** from a separate clone | [28](28-gymsales-side-of-whatsapp.md). The rest of that product is out of scope |
| Infrastructure definitions | **Analysed** for queues, topics, alarms, gateways | [24](24-messaging-infrastructure-and-alerting.md), [25](25-gateway-routing-and-exposure.md). Shared Terraform modules and the MongoDB clusters are still not provided ([17](17-unknowns-and-gaps.md) gap §23) |
| Iris | Not provided | Feature-flag values that change behaviour per location |
| Analytics service | Not provided | Headquarters email insights |
| `external-crm-integrations` | Not provided | Downstream user of consent events. Its queue is defined in the infrastructure. Second pass of 18 December: it also has a public prefix, three more queues for users, memberships and visits, and one alarm; the contract library holds an event for a user created in a third-party system, with consent, and no consumer of that event was found ([33](33-forms-deep-dive.md), section B.7) |
| `php-parity` | Not provided. Found on 18 December in the route tables | Some paths, registration among them, are routed to it outside production, and one push path in production ([25](25-gateway-routing-and-exposure.md)) |
| `bulk-updates` | Not provided. Found on 18 December in the service list, the alarm definitions and the contract library | It has queues for email templates and workflows, and campaign commands in the contract library. What it changes was not traced ([17](17-unknowns-and-gaps.md) gap §21) |
| Front ends: dashboard, member app, web portal, Desk UI | Not provided | Who calls which API, and with what payloads |
| The contract generator ("message-inventory") | Not provided | The authoritative list of events and owners |
| Live class link service | Not provided. Found in the second pass of 18 December in the infrastructure definitions | Everything after a member opens the join link of an online class ([32](32-video-deep-dive.md), section B.2; [17](17-unknowns-and-gaps.md) gap §24) |
| Task-management service, and a backend named `tags` | Not provided. Found in the second pass of 18 December | Receives the tasks that `automations` creates for staff; keeps member journeys and lead campaigns ([29](29-in-app-deep-dive.md), section B.4, and [33](33-forms-deep-dive.md), section B.7; gap §25) |
| Sign-up service, a GoHighLevel integration, an integrators API | Not provided. Found in the second pass of 18 December in the gateway definitions | Possible entry points for forms and for leads created outside Glofox ([33](33-forms-deep-dive.md), section B.7; gap §21) |
| Agreement viewer and the document provider's pages | Not provided | Where a member signs; what protects the link ([33](33-forms-deep-dive.md), sections B.1 and F; gap §26) |
| Agreements service, `live-stream-installer` and the webhook listener in `gopkg` | **Read in the second pass of 18 December** for the paths that reach a member | [32](32-video-deep-dive.md), section B.2, and [33](33-forms-deep-dive.md), section B.1 |

## 10. What changes ripple where

| If you change… | You must also check… |
|---|---|
| A command schema in the contract library | Every publisher: `automations` (hand-written JSON, not the library), `api`, `communications` API, `users`, `auth-v2` |
| The consent endpoint in the Core API | `communications` unsubscribe, inbound SMS and WhatsApp handlers, `automations` unsubscribe |
| `message_configs` or credit collections | Horus and `gopkg` Desk read and write them too |
| `context_data` keys in `automations` | `communications` webhook filter and `communications-reports` storage |
| The push event payload | `communications`, `push-notifications` legacy endpoints, `api`, and `notifier-pusher`, which forwards the event to partners |
| The SMS configuration answer of the `communications` internal API (18 Dec) | Horus and the Twilio runtime of `notifier-pusher`, which reads credentials from it |
| The `SMS_TRIGGERED` event (18 Dec) | Horus as publisher; `notifier-pusher` triage and Twilio runtime as consumers |
| The member record, or the `NEW_MEMBER_ADDED` and `CONSENT_UPDATED` events (18 Dec) | The welcome email in `communications`; the mailing-list, GymSales and partner tasks in `notifier-pusher`, which send the whole record onward |
| The GymSales partner API, or the Glofox webhook that GymSales calls (18 Dec) | The GymSales client and webhook handler in `communications`; the controllers and workers in GymSales |
| A queue name, a filter policy or a receive count in `gf-app-infra` (18 Dec) | The consumer of that queue, and the alarm for it in `gf-cloudwatch-alarms`, which is keyed by queue name |
| A route in `gf-routing-infra` or `gf-v3-infra` (18 Dec) | Which implementation receives the traffic. Several paths have an older and a newer implementation ([25](25-gateway-routing-and-exposure.md), section E) |
| Twilio inbound or status URLs | Per-location Twilio resources (bulk script), Horus and Core API legacy receivers |
