# 11 — Data storage and models

Confidence for this document: CONFIRMED for names and fields, which come from the code that reads and writes them. No database was inspected, so nothing here describes actual contents, sizes or indexes.

**Update of 18 December 2026.** Stores found in the added repositories are listed in section 1.1, the first infrastructure-level retention rules are in section 5, and the personal data map in section 6 has the new places. The definitions of the MongoDB clusters were not in the infrastructure repositories, so their encryption, backups and indexes are still unknown.

## 1. Data stores

| Store | Technology | Used by | Evidence |
|---|---|---|---|
| Core API database | MongoDB | `api`, `communications`, `push-notifications`, `horus`, `automations` (read), `gopkg` | `communications/cmd/communications/main.go:L139` |
| Communications database | MongoDB | `communications` | `communications/cmd/communications/main.go:L143` |
| Desk database | MongoDB | `gopkg` (`desk`), `communications` | `communications/cmd/communications/main.go:L147`, `gopkg/cmd/desk/domain/config.go:L154` |
| Pusher database | MongoDB | `push-notifications` | `communications/cmd/push-notifications/main.go:L87-L88` |
| Automations database | MongoDB | `automations` | `automations/src/main/resources/application.properties:L35-L38` |
| Email report schema `email_report` | MySQL | `communications-reports` | `communications/cmd/communications-reports/migrations/1_initial_setup.up.sql:L2-L42` |
| Attachment bucket | S3 | `communications` | `communications/cmd/communications/main.go:L156-L163` |
| Assets bucket (APNs certificates) | S3 | `push-notifications`, `gopkg` (`desk`) | `communications/cmd/push-notifications/usecases/notification/consumer.go:L171-L178` |
| In-process caches | BigCache | `communications` (location, WhatsApp status, client bundles) | `communications/cmd/communications/config/config.yaml:L58-L67` |

### 1.1 Stores found on 18 December 2026

| Store | Technology | Used by | What it holds | Evidence |
|---|---|---|---|---|
| Reporting database, infrastructure definition | Managed MySQL | `communications-reports` | The `email_report` schema above. Storage encryption on, not publicly reachable; production has a replica and seven days of backups | `gf-app-infra/modules.tf:L2017-L2073`, `gf-app-infra/configs/platform.tfvars:L132-L140` |
| Attachment bucket, infrastructure definition | S3 | `communications` | Email attachments. Every object expires after seven days | `gf-app-infra/modules.tf:L2710-L2718`, `gf-app-infra/modules/s3/main.tf:L41-L51` |
| Queues and dead-letter queues | SQS | Every consumer | Whole commands and events, including recipients and message content, until consumed. By default an unconsumed message is deleted after one day; a dead-letter queue keeps messages 14 days. No encryption attribute is set in the queue definition | `gf-app-infra/modules/sqs/main.tf:L4-L28`, `gf-app-infra/modules/sqs/variables.tf:L47-L63` |
| Topic archive | A delivery stream to an HTTP endpoint, failed records to a bucket | Infrastructure, production | A copy of every message on 45 topics, the `communications` commands topic among them. PARTIALLY VERIFIED: the subscription is made inside a shared module that was not read | [24](24-messaging-infrastructure-and-alerting.md), section F |
| Member copy behind audiences | A MySQL database queried through an analytics query engine | `member-aggregate`, read only | Tables `members`, `branches`, `user_consents`: name, phone, email, device identifier, marketing consent flags. How it is filled is not in the analysed repositories | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L167-L230`, `member-aggregate/cmd/member-aggregate/config/trino.go:L3-L17` |
| Audiences | MongoDB collection `audiences` | `audiences` service | Saved filter sets per location, and shared defaults | `member-aggregate/cmd/audiences/domain/audience_response.go:L3-L18`, `member-aggregate/cmd/audiences/repository/audiences_repository.go:L56-L64` |
| Task cache | Redis | `notifier-pusher` | Which tasks already ran for a queue message. Expires after 30 days | `glofox/packages/notifier-pusher/src/Infra/Redis/RedisTaskCache.ts:L21-L28` |
| Password-reset request counter | Redis | `users` | Requests per member in 24 hours | `users/cmd/users/internal/passwordreset/internal/ratelimit/limiter.go:L43-L57` |
| Password-reset token | Core DB, on the member record | `users` | The token and its expiry. The stored token is read back and sent again until it expires | `users/cmd/users/internal/passwordreset/service.go:L56-L75` |
| WhatsApp messages | A table in GymSales, another product | GymSales | Sender, recipient, text, status, read flag, provider identifier, the Glofox location reference | `gymsales/db/schema.rb:L984-L1006` |

### 1.2 Stores found in the second pass of 18 December 2026

Found while checking in-app, chat, voice, video and form-related communication. None of them is a message store; each holds data that a member typed into a form or that describes contact with a member. Flows are in [29](29-in-app-deep-dive.md), [30](30-chat-deep-dive.md), [31](31-voice-deep-dive.md) and [33](33-forms-deep-dive.md).

| Store | Technology | Used by | What it holds | Evidence |
|---|---|---|---|---|
| Agreements | DynamoDB for the service's records; the signed document is at the document provider. Table names were not read | Agreements service in `gopkg` | Documents, versions and agreements: member, location, status, the platform an agreement was accepted on | `gopkg/cmd/electronic-agreements/serverless.yml:L26-L31`, `gopkg/cmd/electronic-agreements/usecases/agreement.go:L104-L127`, `api/app/Glofox/Domain/ElectronicAgreements/Platform.php:L9-L15` |
| Waiver and terms texts | Core DB, through the monolith's terms model | `api` | A text per location and type, the SMS consent wording among them. The member record holds three acceptance flags | `api/app/Model/TermsCondition.php:L62-L65`, `api/app/Model/User.php:L365-L373` |
| Registration questions and answers | Core DB, on the location and on the member | `api`, `users` | A list of questions per location; the member's answers, which can hold anything the location asked | `api/app/Model/Branch.php:L248-L249`, `api/app/Model/User.php:L374-L376` |
| Interactions on a lead | Core DB, through the monolith's interaction model | `api`; also written by every send path | Type, description, time. Two types are phone calls that staff logged | `api/app/Glofox/Domain/Interactions/InteractionIdentifier.php:L17-L31`, `api/app/Glofox/Domain/Interactions/Http/InteractionsController.php:L186-L194` |
| Lead source fields | Core DB, on the member's lead data | `api` | Contact source, marketing source with details and code, medium, status | `api/app/Glofox/Domain/Leads/Enums/LeadSchemaFields.php:L11-L20` |
| Staff tasks | A task-management service that was not provided | `automations` creates them | Who the task is about, a name, a type, notes, a due time | `automations/common/src/main/java/com/glofox/automations/common/services/task_management/TaskRequest.java:L9-L21` |
| Staff and location records at two support tools | The vendors' systems | `notifier-pusher`, `api`, `gopkg` | Staff email, phone, name and role; location name, website, city and country. No member records | `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L101-L112`, `api/app/Glofox/Domain/Clients/Legacy/LegacyCreateClientHandler.php:L453-L459` |

No retention rule was found for any of these in the code read. The free-text answers and the cancellation reason a member writes can contain sensitive personal data; nothing in the analysed code classifies or limits them.

**The Core API database is shared.** `communications`, `push-notifications` and Horus open it directly and read or write collections the monolith also uses. So do the `users` service, which writes the member's device, phone number and reset token, and `notifier-pusher`, which reads locations and partners and writes the mailing-list signing secret (`users/cmd/users/internal/device/internal/repository/repository.go:L40-L71`, `glofox/packages/notifier-pusher/src/Infra/MongoDB/MongoDBBranchRepository.ts:L49-L68`). There is no service boundary at the data layer. Examples: `communications` reads `users` and `branches` (`communications/cmd/communications/main.go:L267-L270`); Horus declares the same SMS collections that `communications` writes (`horus/app/src/messages/entities/MessageTransaction.ts:L52`, `communications/cmd/communications/internal/model/message_transactions.go:L14-L28`).

## 2. Collections and tables

### Core API database

| Collection | Purpose | Key fields | Written by | Evidence |
|---|---|---|---|---|
| `users` | Members and staff. Holds phone, email, `device`, `consent.<channel>.active`, `receive_marketing` | `_id`, `branch_id`, `namespace`, `active` | Core API; `users` service | `communications/cmd/push-notifications/interfaces/notification_users_repository.go:L18-L27` |
| `branches` | Locations | `_id`, `name`, `email`, `corporate_id`, `namespace`, `country_code`, `timezone_id`, `features` | Core API | `communications/cmd/communications/internal/model/location.go:L13-L46` |
| `clients` | App bundles per namespace | `namespace`, bundles | Not traced | `communications/cmd/communications/internal/repo/clients/repo.go:L18-L29` |
| `message_configs` | SMS sender configuration per location, **including the Twilio sub-account auth token** | `branch_id`, `namespace`, `provider`, `has_opt_out_url`, `transactional`, `marketing`, `mixed` | `communications` | `communications/cmd/communications/internal/model/configuration.go:L19-L58` |
| `message_credits` | SMS credit balance | `branch_id`, `sms.balance` | `communications`, Horus | `communications/cmd/communications/internal/model/message_credits.go:L5-L17` |
| `message_credit_audits` | Ledger of credit, debit and refund | `type`, `credits`, `branch_id`, `request_id`, `credits_remaining` | `communications`, Horus | `communications/cmd/communications/internal/model/message_credit_audits.go:L7-L26` |
| `message_transactions` | One row per SMS send attempt | `request_id`, `initiator_id`, `branch_id`, `body`, `type`, `status`, `users[]` with ID and **phone**, `failure_reason` | `communications`, Horus | `communications/cmd/communications/internal/model/message_transactions.go:L7-L44` |
| `message_reports` | Raw Twilio status callbacks | `request_id`, `branch_id`, `response` | `communications`, Horus | `communications/cmd/communications/internal/model/message_reports.go:L9-L20` |
| `message_bundles`, `message_templates`, `message_topup_requests` | SMS credit bundles for sale, legacy SMS templates, top-up requests | — | Horus | `horus/app/src/messages/entities/MessageBundle.ts:L34`, `horus/app/src/messages/entities/MessageTemplate.ts:L24`, `horus/app/src/messages/entities/messageTopUpRequest.ts:L19` |
| `transactional_messages` | Per-location override of a transactional email template | `branch_id`, `identifier`, `subject`, `content`, `enabled`, `copy` | `communications`, Core API | `communications/cmd/communications/internal/model/transactional_message.go:L18-L33` |
| `transactional_messages_defaults` | Platform default templates | `identifier`, `subject`, `content`, `variables` | Not traced | `communications/cmd/communications/internal/model/transactional_message.go:L35-L53` |
| `push_notifications` | In-app notification feed | `branch_id`, `user_id`, `message`, `is_marketing`, `created` | `communications`, `push-notifications` | `communications/cmd/communications/internal/model/push_notification.go:L10-L24` |
| `announcements`, `access_control_list` | Dashboard announcements feature | — | `communications` | `communications/cmd/communications/init.go:L424-L441` |

### Communications database

| Collection | Purpose | Key fields | Evidence |
|---|---|---|---|
| `consent_schemas` | Schema definitions with consent wording | `schema_id`, `configuration[]` | `communications/cmd/communications/internal/model/consent_schema.go:L44-L61` |
| `location_consent_schemas`, `location_consent_schemas_history` | Schema per location and its change log | `location_id`, `corp_id`, `namespace`, `schema_id` | `communications/cmd/communications/internal/model/location_consent_schema.go:L9-L21` |
| `user_consents` | Purposes per channel per member | `user_id`, `home_location_id`, `namespace`, `corp_id`, `consent` | `communications/cmd/communications/internal/model/user_consent.go:L9-L27` |
| `user_consents_history` | Change log with **IP addresses** | `user_id`, `consent`, `schema_id`, `ip[]`, `updated_by`, `source`, timestamps | `communications/cmd/communications/internal/model/user_consent_history.go:L9-L27` |
| `email_messages` | Staff-sent emails only, with **full subject and content** | `user_id`, `location_id`, `subject`, `content`, `is_marketing`, `source`, `status`, `interaction_id` | `communications/cmd/communications/internal/model/email_message.go:L16-L41` |
| `sms_inbound_messages` | Inbound SMS with **sender phone and text** | `message_sid`, `messaging_service_sid`, `location_id`, `user_id`, `from`, `to`, `message`, `is_read` | `communications/cmd/communications/internal/model/sms_inbound_messages.go:L5-L29` |
| `sms_latest_messages` | Latest message per member for the conversation list | `user_id`, `location_id`, `message`, `message_type`, `unread_count` | `communications/cmd/communications/internal/model/latest_user_messages.go:L5-L23` |
| `message_allowances` | WhatsApp included messages | `channel_type`, `scope_type`, `scope_id`, `included_messages` | `communications/cmd/communications/internal/model/message_allowance.go:L8-L27` |
| `message_usage_counters` | WhatsApp usage per location and month | `channel_type`, `location_id`, `period_start_local`, `period_timezone`, `used` | `communications/cmd/communications/internal/model/message_usage_counters.go:L5-L16` |
| `message_overage_settings` | WhatsApp overage mode | `location_id`, `channel_type`, `overage_mode` | `communications/cmd/communications/internal/model/message_overage_settings.go:L8-L23` |
| `announcements_order` | Ordering for announcements | — | `communications/cmd/communications/init.go:L436` |

### Desk database

| Collection | Purpose | Evidence |
|---|---|---|
| `twilio_bundles` | Twilio registration artefacts per location: trust product, secondary profile, UK and AU bundles, toll-free verifications, brand, campaign, number, alpha sender registration, each with status and rejection reason | `communications/cmd/communications/internal/model/twilio_bundles.go:L11-L41` |
| `sms_country_configurations` | Per-country SMS rules | `communications/cmd/communications/internal/model/sms_country_configs.go:L3-L12` |
| `sms_credit_subscriptions` | Recurring monthly credits | `gopkg/cmd/desk/domain/sms_credit_subscription.go:L16-L27` |

### Pusher database

| Collection | Purpose | Key fields | Evidence |
|---|---|---|---|
| `logs` | One document per push send per platform | `notification_id`, `platform`, `date`, `branch_id`, `bundle`, `namespace`, **`message`**, **`devices[]`**, `user_ids[]`, `feedback`, `success`, `failure`, `topic`, `certificate` | `communications/cmd/push-notifications/domain/notification_entry.go:L24-L46`, `communications/cmd/push-notifications/domain/notification_entry.go:L163-L166` |

### Automations database

Workflows, triggers, campaigns, their execution and history collections, `email_templates` and `configuration`. The list comes from `@Document` annotations and was not analysed field by field. See [20](20-communication-templates-deep-dive.md) for templates.

Four of these collections decide whether a message is requested again, or later. `trigger_target_executions`, `event_trigger_target_executions` and `campaign_message_target_executions` record who was already messaged. `event_actions` holds delayed event-trigger actions and those held for quiet hours. See [23](23-automations-send-decisions.md), sections D and H.

### MySQL `email_report`

| Table | Purpose | Key columns | Evidence |
|---|---|---|---|
| `delivery_events` | Delivered, bounce, deferred, dropped | `event_id` (unique), `message_id`, `event_type`, `event_fields` JSON, **`pii_data` JSON**, `origin`, `origin_entity_id`, `sub_entity`, `sub_entity_id`, `user_id`, `location_id`, `corporate_id` | `communications/cmd/communications-reports/migrations/1_initial_setup.up.sql:L2-L42` |
| `engagement_events` | Click, open, spam report | Same shape | same |

The `pii_data` column holds name, email, phone and IP for the recipient. `automations` encrypts those values before they travel through SendGrid as custom arguments; `communications-reports` decrypts them before storing (`communications/cmd/communications-reports/internal/usecases/webhook/cipher.go:L23-L30`). So they are in clear text at rest in MySQL, as far as application code goes.

## 3. Relationships

### SMS

```mermaid
erDiagram
    LOCATION ||--o| MESSAGE_CONFIG : "has sender setup"
    LOCATION ||--o| MESSAGE_CREDIT : "has balance"
    LOCATION ||--o{ MESSAGE_CREDIT_AUDIT : "ledger"
    LOCATION ||--o{ MESSAGE_TRANSACTION : "sends"
    LOCATION ||--o| TWILIO_BUNDLE : "registrations"
    MESSAGE_TRANSACTION ||--o{ MESSAGE_REPORT : "request_id"
    MESSAGE_TRANSACTION ||--o{ MESSAGE_CREDIT_AUDIT : "request_id"
    MEMBER ||--o{ SMS_INBOUND_MESSAGE : "replies"
    MEMBER ||--o| SMS_LATEST_MESSAGE : "conversation head"
    LOCATION ||--o{ MEMBER : "home location"
    MESSAGE_CONFIG {
        string branch_id
        string provider
        object transactional
        object marketing
        object mixed
    }
    MESSAGE_TRANSACTION {
        string request_id
        string branch_id
        string status
        string body
        array users
    }
    MESSAGE_CREDIT_AUDIT {
        string type
        int credits
        int credits_remaining
        string request_id
    }
```

The join key between a send, its ledger entries and its delivery receipts is `request_id`. It identifies the request that caused the send, not a single message: every recipient of one staff action shares it (`communications/cmd/communications/internal/usecases/sendsms/processing/service.go:L47-L73`). Within one `request_id`, rows are told apart by the recipient's user ID or phone number.

### Consent, email, push and WhatsApp

```mermaid
erDiagram
    LOCATION ||--o| LOCATION_CONSENT_SCHEMA : "uses"
    CONSENT_SCHEMA ||--o{ LOCATION_CONSENT_SCHEMA : "assigned"
    MEMBER ||--o| USER_CONSENT : "purposes"
    USER_CONSENT ||--o{ USER_CONSENT_HISTORY : "changes"
    MEMBER ||--o{ EMAIL_MESSAGE : "staff sends"
    MEMBER ||--o{ PUSH_FEED : "14 day feed"
    LOCATION ||--o{ PUSH_LOG : "delivery log"
    LOCATION ||--o{ MESSAGE_USAGE_COUNTER : "per month"
    LOCATION ||--o| MESSAGE_OVERAGE_SETTING : "mode"
    LOCATION ||--o{ DELIVERY_EVENT : "email insights"
    LOCATION ||--o{ ENGAGEMENT_EVENT : "email insights"
    LOCATION ||--o{ MEMBER : "home location"
    USER_CONSENT {
        string user_id
        string home_location_id
        object consent
    }
    USER_CONSENT_HISTORY {
        string user_id
        string schema_id
        array ip
        string updated_by
        string source
    }
    EMAIL_MESSAGE {
        string user_id
        string location_id
        string subject
        string content
        string status
    }
```

## 4. What is recorded per channel

| Channel | Outbound record | Delivery status | Inbound |
|---|---|---|---|
| SMS | `message_transactions` (every attempt, with phone and body) | `message_reports` (raw callback); latest-message upsert on delivered | `sms_inbound_messages` |
| Email | `email_messages` for four staff source types only; member interaction for all | MySQL events for campaign origin only | Not stored |
| Push | `logs` (per platform) and feed record | Provider feedback inside the log document | Not applicable |
| WhatsApp | Not stored in Glofox. Usage counter and member interaction only. GymSales stores the text ([28](28-gymsales-side-of-whatsapp.md), section G) | Not stored in Glofox. GymSales records it | Not stored in Glofox; consent change only. GymSales stores the text |

A member "interaction" is written to the Core API for sends on every channel (`communications/cmd/communications/internal/interaction/client.go:L18`). It is the only cross-channel history, and it lives in the monolith.

## 5. Retention and deletion

| Data | Rule in code | Evidence |
|---|---|---|
| Push feed (`push_notifications`) | 14-day TTL, stated in comments. The index is not created in this repository | `communications/cmd/push-notifications/interfaces/push_notifications_repository.go:L44-L46` |
| Email attachments in S3 | Deleted after a successful send | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L131` |
| SMS configuration | Deleted when a location's SMS is removed; Twilio sub-account closed | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L560-L581` |
| Email attachment bucket (18 Dec) | Every object expires after seven days. An infrastructure rule, not application code | `gf-app-infra/modules.tf:L2710-L2718` |
| Queue messages (18 Dec) | By default deleted after one day if nothing consumes them; 14 days in a dead-letter queue | `gf-app-infra/modules/sqs/main.tf:L4-L28`, `gf-app-infra/modules/sqs/variables.tf:L47-L63` |
| Reporting database backups (18 Dec) | Seven days in production | `gf-app-infra/configs/platform.tfvars:L132-L140` |
| `notifier-pusher` task cache (18 Dec) | 30 days | `glofox/packages/notifier-pusher/src/Infra/Redis/RedisTaskCache.ts:L21-L28` |
| Password-reset token (18 Dec) | 60 minutes, extended by each new request | `users/.circleci/deployment-config/users/platform.tfvars:L79-L82`, `users/cmd/users/internal/passwordreset/service.go:L56-L75` |
| WhatsApp messages in GymSales (18 Dec) | No clean-up job found by keyword search | [28](28-gymsales-side-of-whatsapp.md), section G |
| Topic archive (18 Dec) | Retention at the destination is not in the analysed repositories | [24](24-messaging-infrastructure-and-alerting.md), section F |
| Everything else | No retention, archiving or purge code found | NOT FOUND in the analysed repositories. The MongoDB clusters are not defined in the infrastructure repositories read on 18 December, so index-based expiry and backups for them could not be checked |

**Member erasure.** No handler was found in `communications`, `communications-reports`, `push-notifications` or Horus that deletes or anonymises a member's communication records when the member is erased. The bulk consent job skips members whose email marks them as anonymised (`communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L594-L610`), which shows anonymisation happens in the Core API; whether it reaches these stores is unknown. A keyword search of the services added on 18 December (`users`, `auth-v2`, `member-aggregate`, `notifier-pusher`) for anonymisation or erasure found only a scrubber for a request header in a log. The copies outside Glofox's own stores are the member copy behind audiences, the mailing list at the provider, the member records sent to GymSales and to partners, and the topic archive. No erasure path for them was found: `notifier-pusher` has no handler for a member-deleted or anonymised event, and the only delete it sends to the mailing-list provider removes a webhook (keyword search of its handlers and mailing-list clients).

## 6. Personal data map

| Data | Where it is stored by communication code |
|---|---|
| Phone number | `message_transactions.users[].phone`, `sms_inbound_messages.from`, MySQL `pii_data`. Added 18 December: `users.metadata.twilio.phone_number` written by `users`; the member copy behind audiences; the GymSales WhatsApp table |
| Email address | MySQL `pii_data`; SendGrid event payloads. Added 18 December: the member copy behind audiences; the list at the mailing-list provider for locations that connected one |
| Message content | `message_transactions.body`, `email_messages.content`, `sms_inbound_messages.message`, `sms_latest_messages.message`, `push_notifications.message`, pusher `logs.message`. Added 18 December: queue and dead-letter messages, the topic archive in production, the GymSales WhatsApp table |
| Sign-in codes and password-reset links (18 Dec) | Inside email commands on the commands topic, and therefore in the queues, dead-letter queues and the archive for as long as those keep a message. The reset token is also on the member record |
| Whole member records (18 Dec) | Sent by `notifier-pusher` to GymSales and to subscribed partners; what those systems keep is outside the analysed repositories, apart from the GymSales WhatsApp table |
| Device push tokens | Pusher `logs.devices[]`; `users.device` |
| IP address | `user_consents_history.ip[]`, MySQL `pii_data` |
| Provider secret | `message_configs.*.auth_token` |
| Free text typed by a member (second pass, 18 Dec) | Answers to a location's registration questions on the member record; the reason in a cancellation request, which travels in a command and in the email it produces. See [33](33-forms-deep-dive.md), sections B.3 and B.6 |
| Member name and email at a document provider (second pass, 18 Dec) | Sent when an agreement is created; what the provider keeps is outside the analysed repositories |
| Staff contact details (second pass, 18 Dec) | Copied to two support tools for studio staff |

Personal data in logs and traces is listed in [14](14-security-and-compliance.md).
