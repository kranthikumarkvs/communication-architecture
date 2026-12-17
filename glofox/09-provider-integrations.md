# 09 — Provider integrations

Confidence for this document: CONFIRMED unless a row says otherwise.

No provider API was called during this analysis. Everything here is read from code and configuration files. No account identifiers, keys or tokens are reproduced.

## Provider matrix

| Channel | Provider | Repository | Integration | Selection logic | Configuration | Evidence |
|---|---|---|---|---|---|---|
| SMS send | Twilio Programmable Messaging | `communications` | `twilio-go` SDK, `CreateMessage` with a messaging service SID | The location's `message_configs` record. A mixed service wins; otherwise marketing or transactional service by `is_marketing`. Twilio picks the actual sender from the service's pool | Per location in MongoDB: sub-account SID, auth token, service SIDs | `communications/cmd/communications/internal/twilio/sms.go:L58-L74`, `communications/cmd/communications/internal/usecases/messageconfiguration/res.go:L53-L65` |
| SMS provisioning | Twilio sub-accounts, Messaging Services, phone numbers, toll-free verification, A2P, alpha senders, regulatory bundles, Event Streams | `communications` | `twilio-go` SDK through a client factory | Country and sender type of the location | Main-account credentials in service configuration | `communications/cmd/communications/internal/twilio/client.go:L140-L200`, `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L233-L272` |
| SMS provisioning, second implementation | Twilio (same APIs) | `gopkg` (`desk`) | `twilio-go` SDK, older version | Operator action in the Desk tool | Desk service configuration | `gopkg/pkg/clients/sms/interfaces/twilio/client.go:L73-L74`, `gopkg/go.mod:L173` |
| SMS webhook validation only | Twilio | `horus` | `twilio` npm package, signature check | Per-branch sub-account token | Branch record | `horus/app/src/messages/domain/twilio/twilioWebhookValidator.ts:L21-L39`, `horus/package.json:L58` |
| Email send | SendGrid | `communications` | Plain HTTPS `POST /v3/mail/send` with a bearer key. No SDK | Sub-user by `sub_user_type`, environment and three hardcoded corporate IDs | Six API keys in service configuration | `communications/cmd/communications/internal/sendgrid/client.go:L38-L79`, `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210` |
| Email events | SendGrid Event Webhook | `communications` | `sendgrid-go` helper for ECDSA signature verification | Tries each of four configured public keys | Four verification keys | `communications/cmd/communications/internal/usecases/webhook/payload.go:L80-L135` |
| Email inbound | SendGrid Inbound Parse | `communications` | `sendgrid-go` helper to parse the multipart post | Used only for mail-to unsubscribe | Mail-to address in configuration | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L177-L234` |
| Email fallback | SendGrid SMTP | `api` | CakePHP mailer over SMTP on port 587 | Only when publishing to `communications` throws | Credentials from environment variables | `api/app/Glofox/Domain/Transactional/Sender.php:L91-L117`, `api/app/Config/email.php:L48-L109` |
| Push, Android | Firebase Cloud Messaging | `communications` (`push-notifications`) | Firebase Admin SDK v4, one message per token | Token longer than 64 characters | One project ID and service-account credentials | `communications/cmd/push-notifications/usecases/notification/consumer.go:L516-L523`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L565-L617` |
| Push, iOS | Apple Push Notification service | `communications` (`push-notifications`) | `apns2` library, certificate authentication, production host | Token of 64 characters or fewer; certificate by namespace, then by bundle | PEM certificate per app in S3; one certificate password in configuration | `communications/pkg/clients/apple/interfaces/apns.go:L36-L73`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L162-L209` |
| WhatsApp | GymSales (internal bridge; real provider not visible) | `communications` | HTTPS JSON with bearer key and `Idempotency-Key` | Single provider | Host, API key, webhook secret, timestamp window | `communications/cmd/communications/internal/gymsales/client.go:L22-L28`, `communications/cmd/communications/internal/gymsales/client.go:L116-L146` |
| Email design | BeeFree | `communications`, `automations` | HTTPS: design JSON to HTML; editor login token | Used when a design JSON is supplied instead of HTML | Host and credentials in configuration | `communications/cmd/communications/internal/beefree/client.go:L39-L48`, `automations/src/main/resources/application.properties:L171` |
| Content moderation | Azure OpenAI | `communications` | HTTPS chat-completions call with an API key header | Called by the Core API through an internal route | Endpoint in code, key in configuration | `communications/cmd/communications/internal/azureopenai/client.go:L17`, `communications/cmd/communications/internal/azureopenai/client.go:L117` |
| Email marketing sync | Mailchimp | `api` | Webhook route and bulk-update actions | — | — | PARTIALLY VERIFIED. Routes exist (`api/app/Config/routes/2.2/webhooks.php:L3-L12`); the integration was not traced |

Dependency versions: `communications/go.mod:L6` (Firebase), `communications/go.mod:L43` (apns2), `communications/go.mod:L47` (sendgrid-go), `communications/go.mod:L52` (twilio-go).

## Channel to provider

```mermaid
flowchart LR
    subgraph Channels
        SMS["SMS"]
        EMAIL["Email"]
        PUSH["Push"]
        WA["WhatsApp"]
    end
    subgraph Glofox["Glofox services"]
        COMMS["communications"]
        PN["push-notifications"]
        API["api, fallback only"]
        DESK["gopkg desk, provisioning"]
    end
    subgraph Providers
        TW["Twilio"]
        SG["SendGrid"]
        FCM["Firebase Cloud Messaging"]
        APNS["Apple APNs"]
        GS["GymSales"]
        UNK["WhatsApp provider<br/>not visible"]
    end
    SMS --> COMMS --> TW
    DESK --> TW
    EMAIL --> COMMS --> SG
    API -. "SMTP fallback" .-> SG
    PUSH --> COMMS --> PN
    PN --> FCM
    PN --> APNS
    WA --> COMMS --> GS -.-> UNK
```

## Twilio

**Account model.** One main account owns a sub-account per location. The sub-account SID and auth token are stored on the location's `message_configs` record and used for every send (`communications/cmd/communications/internal/model/configuration.go:L46-L54`, `communications/cmd/communications/internal/usecases/sendsms/service.go:L273-L292`). One corporate group in New Zealand is the exception: its locations share one account and short codes, set up by copying a fixed configuration (`communications/cmd/communications/internal/repo/configuration/repo.go:L132-L163`).

**What is created per location** (`communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L310-L434`):

| Sender setup | Created | When |
|---|---|---|
| Split | Two messaging services, one transactional and one marketing; optionally two Notify services | Default |
| Mixed | One messaging service for both purposes, with an A2P event stream | United States and Canada, and only for two named corporate groups |
| Toll-free | Two toll-free numbers purchased and a toll-free-verification event stream | United States and Canada under the split setup |

**Callbacks from Twilio.**

| Callback | Route in `communications` | Evidence |
|---|---|---|
| Message status | `/communications/v1/webhook-handlers/twilio/sms-status` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L108` |
| Inbound message | `…/twilio/{locationId}/sms-inbound` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L109` |
| Inbound to shared short code | `…/twilio/short-codes/{twilioSubaccountId}/sms-inbound` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L110` |
| Regulatory profile status, Australia and United Kingdom | `…/au/{locationId}/profile-status`, `…/uk/{locationId}/profile-status` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L111-L112` |
| Toll-free verification events | `…/{locationId}/tfv` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L113` |
| A2P registration events | `…/{locationId}/a2p-registration` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L114` |
| Alpha sender status | `…/{locationId}/alpha-sender-status` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L115` |

Older callback receivers still exist in Horus (`horus/app/src/messages/routes/nonAuthenticated/messageReports.ts:L43-L73`), in the Core API (`api/app/Config/routes/2.2/webhooks.php:L14-L23`) and in Desk (`gopkg/cmd/desk/usecases/sms/http.go:L38-L110`). Which URLs are registered on live Twilio resources is runtime configuration.

**Signature validation.** Implemented with the location's auth token, enforced only when the environment name is `platform` (`communications/cmd/communications/internal/usecases/webhook/auth.go:L39-L67`, `communications/cmd/communications/internal/usecases/webhook/auth.go:L119-L129`).

**Error handling.** A failed `CreateMessage` refunds the credits and records a failed transaction (`communications/cmd/communications/internal/usecases/sendsms/service.go:L200-L220`). There is no retry inside the client. Twilio error codes are not mapped to categories in `communications`. Horus has a converter for its own reports (`horus/app/src/messages/types/twilioErrorCodeConverter.ts:L1-L19`, PARTIALLY VERIFIED: file present, mapping not reviewed).

## SendGrid

**Account model.** Sub-users: test, system, shared customer, and one per corporate group with its own sending domain (three in code, one of them a placeholder). Selection is in `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210`. Outside the `plat` environment everything goes through the test sub-user.

**Request.** One HTTPS call per recipient. The body carries from, reply-to, personalisation, HTML content, attachments, headers and `custom_args` with the message's context data (`communications/cmd/communications/internal/sendgrid/mailer.go:L43-L77`, `communications/cmd/communications/internal/model/mail.go:L76-L78`).

**Response handling.** Status outside 200–300 is an error. The response body is logged. The provider message ID header is not read (`communications/cmd/communications/internal/sendgrid/client.go:L54-L76`).

**Events.** See [04](04-email-deep-dive.md), section C.5.

**Not found:** use of SendGrid templates, suppression-list APIs, scheduled sends, IP pools, categories, or any domain-authentication automation.

## Firebase Cloud Messaging and Apple APNs

See [05](05-push-notifications-deep-dive.md). Two points matter for provider strategy:

- The code initialises one Firebase project and sends every Android token through it (`communications/cmd/push-notifications/usecases/notification/consumer.go:L516-L523`). How white-label Android apps are registered against that project is not visible in code.
- APNs uses certificate authentication with one certificate file per app in S3, uploaded through Desk (`gopkg/cmd/desk/usecases/mobileapps/service.go:L80-L87`). Certificates expire yearly; the only detection in code is a warning when a send fails (`communications/cmd/push-notifications/usecases/notification/consumer.go:L399-L408`).

## GymSales

See [06](06-whatsapp-deep-dive.md). Endpoints used: templates, WhatsApp status, outbound messages, conversations, unread status (`communications/cmd/communications/internal/gymsales/client.go:L22-L28`). Inbound webhook verified by HMAC (`communications/pkg/http/middleware/hmac.go:L29-L70`).

## BeeFree

Used in two places. `communications` converts a design JSON to HTML for staff sends and issues editor login tokens to the dashboard (`communications/cmd/communications/internal/beefree/client.go:L39-L48`, `communications/cmd/communications/internal/beefree/auth_client.go:L16`). `automations` stores designs with its email templates and renders them when a workflow runs (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BeeFreeEmailActionExecutor.java:L64-L94`).

## Azure OpenAI

One internal route, `/communications-internal/v1/messages/moderate`, forwards message text to a chat-completions deployment and returns a moderation verdict. The Core API calls it and caches the answer for ten minutes (`api/app/Glofox/Domain/Communications/Services/CommunicationsClient.php:L91-L126`). The endpoint host is a constant in source (`communications/cmd/communications/internal/azureopenai/client.go:L17`). Message text, which can contain personal data, leaves the platform on this call.

## Supporting services

| Service | Used for | Evidence |
|---|---|---|
| AWS SNS and SQS | All asynchronous messaging | [15](15-cross-repository-dependencies.md) |
| AWS S3 | Email attachments, APNs certificates | `communications/cmd/communications/internal/attachment/client.go:L32-L49` |
| Slack | Alerts for consent jobs, SMS provisioning, SMS status | `communications/cmd/gk/slack/publisher.go:L43-L76` |
| Honeycomb through OpenTelemetry | Traces | `communications/cmd/communications/config/config.yaml:L12-L21` |
| Sentry | Error reporting | `communications/cmd/communications/config/config.yaml:L22-L24` |
| New Relic | Present in configuration, disabled in the platform environment | `communications/cmd/communications/config/config.yaml:L25-L27` |
| Iris | Feature flags (internal service) | `communications/cmd/communications/main.go:L191-L192` |
| LaunchDarkly | Feature flags in `push-notifications`, Horus, `api`, `gopkg` | `horus/package.json:L43`, `api/composer.json:L68` |

## Where credentials live

| Secret | Location | Evidence |
|---|---|---|
| Twilio main-account credentials | Service configuration, injected from a secrets manager | `communications/cmd/communications/config/config.yaml:L115-L118` |
| Twilio sub-account auth tokens | MongoDB `message_configs`, one per location, read as plain strings by the application | `communications/cmd/communications/internal/model/configuration.go:L46-L54`, `communications/cmd/communications/internal/repo/configuration/repo.go:L51-L87` |
| SendGrid API keys and webhook keys | Service configuration | `communications/cmd/communications/config/config.yaml:L28-L39` |
| Firebase service-account JSON | Service configuration, written to a local file at start-up | `communications/cmd/push-notifications/main.go:L189-L204` |
| APNs certificates | S3 objects; one shared certificate password in configuration | `communications/cmd/push-notifications/usecases/notification/consumer.go:L171-L178` |
| GymSales API key and webhook secret | Service configuration | `communications/cmd/communications/config/config.yaml:L108-L112` |

Whether the MongoDB fields are encrypted at rest is an infrastructure property and is not visible in code.

## What was not found

| Capability | Status |
|---|---|
| A second provider for any channel, or automatic failover | NOT FOUND in the analysed repositories |
| A provider-neutral abstraction that would let a provider be swapped by configuration | PARTIALLY VERIFIED. `message_configs` has a `provider` field whose only value in code is Twilio (`communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L139-L153`). Email has a mailer interface with one implementation |
| Provider cost or usage reconciliation | NOT FOUND. Command-line jobs collect SMS metrics for reporting (see [13](13-observability-and-operations.md)) |
| Provider rate-limit handling (HTTP 429 back-off) | NOT FOUND |
| The service behind `SMS_TRIGGERED` that actually calls Twilio for the Horus path | NOT FOUND. See [17](17-unknowns-and-gaps.md) |
