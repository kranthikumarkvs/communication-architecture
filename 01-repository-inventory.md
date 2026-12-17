# 01 — Repository inventory

All five folders under `glofoxinc/` were inventoried. Each is an independent git repository. The parent folder is not a repository.

## Summary table

| Repository | Purpose | Communication capabilities | Language and framework | Key dependencies | Primary evidence |
|---|---|---|---|---|---|
| `communications` | Communications domain services: delivery for all channels, consent, provider webhooks, email insights | Email, SMS, WhatsApp, push, consent, unsubscribe, templates, conversations, SMS sender provisioning, content moderation | Go (README states 1.24), `gorilla/mux`, in-house `gk` application kit | Twilio SDK, SendGrid helpers, Firebase Admin SDK, `apns2`, AWS SDK (SNS, SQS, S3), MongoDB driver, MySQL (reports), `message-libs-go` | `communications/cmd/communications/main.go:L97-L556` |
| `automations` | Decides when to send: workflows, triggers, event triggers, campaigns | Publishes send commands for email, SMS, push, WhatsApp; pre-send consent check; email templates; unsubscribe link | Java 17, Spring Boot 3.3.3, Gradle multi-module | AWS SNS and SQS, MongoDB, BeeFree, ShedLock, Pipelinr | `automations/build.gradle:L2` and `automations/src/main/resources/application.properties:L82-L105` |
| `api` | "Core API" monolith. Service-level deprecated per its README | User record and legacy consent fields, consent orchestration, transactional email triggers, legacy push and message routes, legacy Twilio inbound webhook | PHP 7.4, CakePHP 2.10 | `message-libs-php`, `eventkit-php`, Guzzle, AWS SDK, MongoDB | `api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L43-L102` |
| `horus` | Legacy reporting and SMS service | SMS send endpoints (publish only), SMS credit top-ups and bundles, SMS reports, Twilio status callback | TypeScript, Fastify 4, Mongoose 6 | `@glofoxinc/eventkit`, `twilio` (signature validation only), AWS SDK | `horus/app/src/messages/services/messageService.ts:L77-L113` |
| `gopkg` | Go monorepo of twelve services. **Desk** is the relevant one: backend of the internal support tool | SMS enablement and sender registration, SMS balance and top-up via Horus, proxy to `communications`, SMS credit subscriptions, APNs certificate asset paths | Go (README states 1.25), `gorilla/mux` | Twilio SDK, MongoDB driver, Stripe, LaunchDarkly | `gopkg/cmd/desk/usecases/sms/http.go:L38-L110` |

Ownership evidence: `communications/CODEOWNERS` assigns the whole repository to the GitHub team `@glofoxinc/connect`. `api/CODEOWNERS` assigns the communications, notifications and consent paths to the same team (lines 79, 106, 140–141, 153, 157–161, 208–209, 220, 233–234) and dictionaries to `@glofoxinc/locations-squad` (lines 83, 194). `automations/.github/CODEOWNERS:L1` assigns that whole repository to `@glofoxinc/connect` as well. No `CODEOWNERS` file was found in `horus` or `gopkg`.

---

## `communications`

| Aspect | Finding | Evidence |
|---|---|---|
| Binaries | `communications` (HTTP API plus queue consumers), `push-notifications`, `communications-reports`, `cli`, and fourteen one-off operational commands | `communications/cmd/communications/main.go:L97`, `communications/cmd/push-notifications/main.go:L45`, `communications/cmd/communications-reports/main.go:L40`, `communications/cmd/cli/main.go:L10` |
| Shared kit | `cmd/gk` wraps routing, handlers, config, logging and middleware. `pkg/` holds JWT, HTTP middleware, SQS helpers, observability, DB drivers | `communications/cmd/gk/middleware.go:L30-L137` |
| HTTP surface | Public routes under `/communications/v1/…`, internal routes under `/communications-internal/v1/…`, provider webhooks under `/communications/v1/webhook-handlers/…` and `/communications/v2/webhook-handlers/sendgrid`, plus Core-API-parity routes (`/2.0/messages/…`, announcements) | `communications/cmd/communications/internal/usecases/webhook/handler.go:L106-L117` |
| API definitions | Generated Swagger and OpenAPI files per binary | `communications/cmd/communications/docs/openapi.yaml:L1` |
| Background workers | Eight SQS consumers registered when `COMMUNICATIONS_CONSUMERS_ENABLED` is not false. One consumer in `push-notifications`, one in `communications-reports` | `communications/cmd/communications/main.go:L406-L417`, `communications/cmd/communications/init.go:L204-L247` |
| Scheduled jobs | Not found in the analysed repository. Bulk consent processing is queue-driven, not scheduled. | — |
| Event producers | SNS publisher for commands, events and webhook events | `communications/cmd/communications/internal/sns/publisher.go:L51-L64` |
| Databases | MongoDB, three logical databases on one cluster (Core API, Communications, Desk). MySQL schema `email_report` for the reports binary. MongoDB `pusher` database for push logs | `communications/cmd/communications/main.go:L139-L148`, `communications/cmd/communications-reports/migrations/1_initial_setup.up.sql:L2-L20` |
| Object storage | S3 bucket for email attachments; S3 assets bucket for APNs certificates | `communications/cmd/communications/main.go:L156-L163`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L171-L178` |
| Caches | In-process BigCache for location info, WhatsApp status and client bundles | `communications/cmd/communications/main.go:L169-L179`, `communications/cmd/communications/init.go:L327-L334` |
| Configuration | YAML embedded in the binary, every value an environment placeholder | `communications/cmd/communications/config/config.yaml:L1-L118`, `communications/cmd/communications/config/config.go:L18-L50` |
| Infrastructure definitions | Terraform variable files for four deployables in seven environments. They name queues, topics, buckets and environment variables. The Terraform modules themselves are not in the repository | `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L1-L40` |
| Local infrastructure | LocalStack scripts create the topics, queues and SNS filter policies for development | `communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L55-L117` |
| Tests | 401 Go test files. By area: send email 15, send SMS 5, WhatsApp 13, consent 10, webhooks 18, push-notifications 33, reports 22. Integration test folders exist for `communications` and `communications-reports` | Automated test (file counts taken on the pinned commit) |

Declared but not traced: `go-redis` appears in `go.mod` and one interface file (`communications/pkg/aws/redis_interfaces.go:L1`). No Redis use was found in the send paths.

## `automations`

| Aspect | Finding | Evidence |
|---|---|---|
| Modules | `interfaces:web`, `interfaces:scheduler`, `interfaces:events`, `common`, `workflows`, `triggers`, `executors`, `infrastructure`, `admin`, `unsubscribe` | `automations/settings.gradle:L1-L14` |
| Entry point | Spring Boot application, port 8084, context path `/automations-api` | `automations/src/main/resources/application.properties:L1-L4` |
| HTTP surface | `v3/automations/{workflows,campaigns,enterprise-campaigns,email-templates,unsubscribe,health}` and `private/admin` | `automations/interfaces/web/src/main/java/com/glofox/automations/interfaces/web/controllers/UnsubscribeController.java:L14-L16` |
| Scheduled jobs | Three cron schedulers guarded by ShedLock: triggers every 30 minutes, event actions every minute, campaign messages every 2 minutes | `automations/src/main/resources/application.properties:L82-L85`, `automations/interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/triggers/TriggerExecutionScheduler.java:L24-L25` |
| Event consumers | Nine internal SQS queues | `automations/src/main/resources/application.properties:L94-L102` |
| Event producers | One SNS topic: communications commands | `automations/src/main/resources/application.properties:L103` |
| Databases | MongoDB, two logical databases: its own and the Core API database | `automations/src/main/resources/application.properties:L35-L38` |
| Outbound HTTP | Core API, memberships, bookings, payments, analytics, member aggregate, task management, audiences, locations, Iris feature flags, BeeFree, communications | `automations/src/main/resources/application.properties:L107-L176` |
| Channel executors | Factory selects SMS, EMAIL, PUSH or WHATSAPP executor | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L37-L63` |
| Tests | 584 Java test files and a `scenario_tests` module with 161 files | Automated test (file counts) |

## `api` (Core API)

| Aspect | Finding | Evidence |
|---|---|---|
| Status | README states it is service-level deprecated and must not receive new capability | `api/README.md:L22-L26` |
| Communications client | HTTP client for `communications` internal endpoints: upload attachment, moderate message, user consents, location consent schema | `api/app/Glofox/Domain/Communications/Services/CommunicationsClient.php:L27-L32` |
| Event producers | `SendEmailV1`, `SEND_EMAIL_TO_ADDRESS`, mobile notification initiated, consent updated | `api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L77-L84`, `api/app/Glofox/Domain/Notifications/Services/NotificationsPublisher.php:L19-L23` |
| Event consumers | Handler for the `UpdateUserConsentCommand` published by `communications` | `api/app/Glofox/Domain/AsyncEvents/Handlers/UpdateUserConsentCommandHandler.php:L11-L33` |
| Consent | `PATCH /2.2/members/:id/consent`; services V2 and V3 | `api/app/Config/routes/2.2/members.php:L33-L44` |
| Legacy routes still declared | Push notifications, message templates, Twilio inbound webhook, Mailchimp webhook | `api/app/Config/routes/2.2/webhooks.php:L15-L18`, `api/app/Config/routes/2.0/messages.php:L4-L31` |
| Direct provider access | SendGrid SMTP configuration used as a fallback only | `api/app/Config/email.php:L87-L96`, `api/app/Glofox/Domain/Transactional/Sender.php:L112-L117` |
| Database | MongoDB (Core database). Collections read by other services include `users`, `branches`, `message_configs`, `message_credits`, `transactional_messages` | `api/CODEOWNERS:L208-L234` |
| Tests | Test folders exist for Communications (6 files), Consent (16), Notifications (23) | Automated test (file counts) |

## `horus`

| Aspect | Finding | Evidence |
|---|---|---|
| Modules | `messages` (SMS), `revenue`, `trainerPerformance`, `userReports`, `health` | `horus/app/src/messages/routes/index.ts:L1-L16` |
| SMS routes | Send, report, overview, metadata, top-ups, bundles, credits, automated messages, Twilio status callback | `horus/app/src/messages/routes/jwtAuthenticated/v1/messages.ts:L22-L106`, `horus/app/src/messages/routes/nonAuthenticated/messageReports.ts:L43-L73` |
| Event producers | Publishes an SMS event and a sub-account event to SNS | `horus/app/src/messages/services/awsService.ts:L13-L23` |
| Database | MongoDB through Mongoose. Collections `message_bundles`, `message_configs`, `message_credits`, `message_credit_audits`, `message_reports`, `message_templates`, `message_transactions`, `message_topup_requests` | `horus/app/src/messages/entities/MessageTransaction.ts:L52` |
| Configuration | Environment variables read in one file | `horus/config/default.js:L3-L68` |
| Infrastructure definitions | Terraform variable files per environment | `horus/.circleci/deployment-config/horus/platform.tfvars:L24-L38` |
| Tests | 22 files under the messages test folder | Automated test (file counts) |

## `gopkg`

| Aspect | Finding | Evidence |
|---|---|---|
| Services | `access-control`, `calculate-releases`, `desk`, `electronic-agreements`, `gympass-branch-creator`, `gympass-installer`, `imports`, `live-stream-installer`, `member-transfer`, `oauth`, `reports`, `webhooks` | `gopkg/cmd/desk/main.go:L118` |
| Communication-relevant service | `desk` only. `imports` and `member-transfer` carry consent and phone fields when moving members but do not send messages (not traced further) | `gopkg/cmd/desk/usecases/sms/http.go:L38-L110` |
| Desk SMS routes | Enable, alpha sender, welcome message, country availability, balance, bundles, top-up, address, senders, toll-free verification, regulatory bundle, conversations config, two Twilio webhooks | `gopkg/cmd/desk/usecases/sms/http.go:L38-L110` |
| Desk proxy to `communications` | Four routes forwarded verbatim | `gopkg/cmd/desk/usecases/communications/http.go:L24-L45`, `gopkg/cmd/desk/interfaces/internal_services/communications_service.go:L38-L40` |
| Own Twilio client | `pkg/clients/sms` wraps the Twilio SDK for addresses, senders, numbers, regulatory bundles and toll-free verification | `gopkg/pkg/clients/sms/interfaces/twilio/client.go:L73-L74`, `gopkg/pkg/clients/sms/sms-setup.go:L84-L200` |
| SMS credit subscriptions | CRUD on a monthly credit allocation per branch | `gopkg/cmd/desk/usecases/smscreditsubscriptions/http.go:L23-L26`, `gopkg/cmd/desk/domain/sms_credit_subscription.go:L16-L27` |
| Architecture decision records | `adr/0001` to `adr/0010`. None concerns communications | `gopkg/adr/0009-microservice-abstraction.md:L1` |
| Tests | 34 Go test files across Desk SMS and `pkg/clients/sms` | Automated test (file counts) |

---

## Cross-repository dependency map

```mermaid
flowchart TB
    AUTO["automations"]
    CORE["api (Core API)"]
    COMMS["communications"]
    PUSH["push-notifications<br/>(in communications repo)"]
    REP["communications-reports<br/>(in communications repo)"]
    HORUS["horus"]
    DESK["gopkg / desk"]
    EXT1["notifier-pusher<br/>NOT PROVIDED"]
    EXT2["users service<br/>NOT PROVIDED"]

    AUTO -- "SNS commands: SendEmailV1, SendSMSV1, SEND_PUSH, SEND_WHATSAPP" --> COMMS
    AUTO -- "HTTP GET consent-status" --> COMMS
    AUTO -- "HTTP update email consent" --> CORE
    CORE -- "SNS commands: SendEmailV1, SEND_EMAIL_TO_ADDRESS" --> COMMS
    CORE -- "HTTP consents, schemas, moderation, attachments" --> COMMS
    COMMS -- "HTTP members, staff, consent PATCH, interactions, dictionaries" --> CORE
    COMMS -- "SNS UpdateUserConsentCommandV1" --> CORE
    COMMS -- "SNS MOBILE_NOTIFICATION_INITIATED" --> PUSH
    CORE -- "SNS MOBILE_NOTIFICATION_INITIATED" --> PUSH
    COMMS -- "SNS webhook events" --> REP
    DESK -- "HTTP SMS configuration proxy" --> COMMS
    DESK -- "HTTP balance, bundles, top-up" --> HORUS
    HORUS -- "HTTP latest message upsert" --> COMMS
    HORUS -. "SNS SMS_TRIGGERED" .-> EXT1
    PUSH -. "SNS device registration events" .-> EXT2
    EXT2 -. "SNS SEND_EMAIL_FROM_TEMPLATE, NEW_MEMBER_ADDED" .-> COMMS
    COMMS --- DB[("Shared MongoDB<br/>Core, Communications, Desk databases")]
    CORE --- DB
    HORUS --- DB
    DESK --- DB
    AUTO --- DB
```

Solid lines are confirmed in the code of both ends or in the calling end plus the shared contract. Dotted lines end in a repository that was not provided; the edge is known only from the caller or from `message-libs-go`. Details and evidence for every edge are in [15-cross-repository-dependencies.md](15-cross-repository-dependencies.md).

## Answers to the discovery questions

| Question | Answer |
|---|---|
| Which repository initiates communication? | `automations` (automated), `api` (transactional email, group push), `communications` HTTP API (staff sends from dashboard and apps), `horus` (legacy SMS). A `users` service and `notifier-pusher` also initiate but were not provided. |
| Which constructs messages? | Content is authored upstream. `automations` resolves its own merge tags before publishing. `communications` resolves a second set of tokens, appends SMS suffixes and renders transactional templates. |
| Which sends messages? | `communications` for email, SMS and WhatsApp. `push-notifications` for FCM and APNs. |
| Which manages preferences? | `communications` (purpose-level consent) and `api` (legacy per-channel flags on the user). |
| Which processes provider callbacks? | `communications` (SendGrid, Twilio, GymSales). Legacy Twilio callbacks also exist in `horus`, `api` and `gopkg/cmd/desk`. |
| Which stores delivery status? | SMS: `message_reports` in the Core database. Email: MySQL `email_report` via `communications-reports`. Push: `logs` in the `pusher` database. WhatsApp: GymSales. |
| Which manages templates? | Four stores: see [20](20-communication-templates-deep-dive.md). |
