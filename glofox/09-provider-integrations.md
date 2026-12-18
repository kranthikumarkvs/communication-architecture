# 09 — Provider integrations

Confidence for this document: CONFIRMED unless a row says otherwise.

**Update of 18 December 2026.** Three provider facts changed after the added repositories were read. The older Horus SMS path sends through **Twilio Notify** from `notifier-pusher`. The WhatsApp provider behind GymSales is **Twilio**. The mailing-list integration is implemented in `notifier-pusher` and a Core API webhook. Rows that changed are marked "18 Dec". Details: [26](26-notifier-pusher-and-horus-sms.md), [28](28-gymsales-side-of-whatsapp.md).

**Second pass of 18 December 2026.** Four vendors were added to the matrix after a check of in-app, chat, voice, video and form-related communication: a document signing provider, two support tools for studio staff, and a bot check. None of them is a channel to members. The Intercom row, listed as not read, is now read. Details: [30](30-chat-deep-dive.md) for the support tools, [33](33-forms-deep-dive.md) for the signing provider and the bot check.

No provider API was called during this analysis. Everything here is read from code and configuration files. No account identifiers, keys or tokens are reproduced.

## Provider matrix

| Channel | Provider | Repository | Integration | Selection logic | Configuration | Evidence |
|---|---|---|---|---|---|---|
| SMS send | Twilio Programmable Messaging | `communications` | `twilio-go` SDK, `CreateMessage` with a messaging service SID | The location's `message_configs` record. A mixed service wins; otherwise marketing or transactional service by `is_marketing`. Twilio picks the actual sender from the service's pool | Per location in MongoDB: sub-account SID, auth token, service SIDs | `communications/cmd/communications/internal/twilio/sms.go:L58-L74`, `communications/cmd/communications/internal/usecases/messageconfiguration/res.go:L53-L65` |
| SMS provisioning | Twilio sub-accounts, Messaging Services, phone numbers, toll-free verification, A2P, alpha senders, regulatory bundles, Event Streams | `communications` | `twilio-go` SDK through a client factory | Country and sender type of the location | Main-account credentials in service configuration | `communications/cmd/communications/internal/twilio/client.go:L140-L200`, `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L233-L272` |
| SMS provisioning, second implementation | Twilio (same APIs) | `gopkg` (`desk`) | `twilio-go` SDK, older version | Operator action in the Desk tool | Desk service configuration | `gopkg/pkg/clients/sms/interfaces/twilio/client.go:L73-L74`, `gopkg/go.mod:L173` |
| SMS webhook validation only | Twilio | `horus` | `twilio` npm package, signature check | Per-branch sub-account token | Branch record | `horus/app/src/messages/domain/twilio/twilioWebhookValidator.ts:L21-L39`, `horus/package.json:L58` |
| SMS send, older Horus path (18 Dec) | Twilio Notify | `glofox` (`notifier-pusher`, Twilio runtime) | `twilio` npm package. One Notify notification per message, with an SMS binding per recipient and a status callback to Horus | The location's configuration, fetched from `communications` on an internal route: mixed if present, else by message type, else default credentials of the runtime | Account SID, auth token and Notify service SID per location, returned by `communications`; default credentials as secret references in the deployment configuration | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72`, `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L123-L169`, `glofox/packages/notifier-pusher/package.json:L37-L48` |
| Email send | SendGrid | `communications` | Plain HTTPS `POST /v3/mail/send` with a bearer key. No SDK | Sub-user by `sub_user_type`, environment and three hardcoded corporate IDs | Six API keys in service configuration | `communications/cmd/communications/internal/sendgrid/client.go:L38-L79`, `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210` |
| Email events | SendGrid Event Webhook | `communications` | `sendgrid-go` helper for ECDSA signature verification | Tries each of four configured public keys | Four verification keys | `communications/cmd/communications/internal/usecases/webhook/payload.go:L80-L135` |
| Email inbound | SendGrid Inbound Parse | `communications` | `sendgrid-go` helper to parse the multipart post | Used only for mail-to unsubscribe | Mail-to address in configuration | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L177-L234` |
| Email fallback | SendGrid SMTP | `api` | CakePHP mailer over SMTP on port 587 | Only when publishing to `communications` throws | Credentials from environment variables | `api/app/Glofox/Domain/Transactional/Sender.php:L91-L117`, `api/app/Config/email.php:L48-L109` |
| Push, Android | Firebase Cloud Messaging | `communications` (`push-notifications`) | Firebase Admin SDK v4, one message per token | Token longer than 64 characters | One project ID and service-account credentials | `communications/cmd/push-notifications/usecases/notification/consumer.go:L516-L523`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L565-L617` |
| Push, iOS | Apple Push Notification service | `communications` (`push-notifications`) | `apns2` library, certificate authentication, production host | Token of 64 characters or fewer; certificate by namespace, then by bundle | PEM certificate per app in S3; one certificate password in configuration | `communications/pkg/clients/apple/interfaces/apns.go:L36-L73`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L162-L209` |
| WhatsApp | GymSales (internal bridge to Twilio, see the next row) | `communications` | HTTPS JSON with bearer key and `Idempotency-Key` | Single provider | Host, API key, webhook secret, timestamp window | `communications/cmd/communications/internal/gymsales/client.go:L22-L28`, `communications/cmd/communications/internal/gymsales/client.go:L116-L146` |
| WhatsApp, behind GymSales (18 Dec) | Twilio | `gymsales` (another product; only this path was read) | Twilio client, `messages.create` with `whatsapp:` addresses. A template is sent as a content identifier with variables | The company's WhatsApp number, else a default number for the country | One Twilio sub-account per WhatsApp number, held in GymSales | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L65-L73`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L75-L96`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L115-L141`, `gymsales/app/services/message_sender/whatsapp.rb:L20-L28` |
| Email design | BeeFree | `communications`, `automations` | HTTPS: design JSON to HTML; editor login token | Used when a design JSON is supplied instead of HTML | Host and credentials in configuration | `communications/cmd/communications/internal/beefree/client.go:L39-L48`, `automations/src/main/resources/application.properties:L171` |
| Content moderation | Azure OpenAI | `communications` | HTTPS chat-completions call with an API key header | Called by the Core API through an internal route | Endpoint in code, key in configuration | `communications/cmd/communications/internal/azureopenai/client.go:L17`, `communications/cmd/communications/internal/azureopenai/client.go:L117` |
| Mailing-list sync (18 Dec) | Mailchimp | `glofox` (`notifier-pusher`, Mailchimp runtime) and `api` | The member is created or updated in the list when a member changes. `notifier-pusher` registers a webhook on the list; the Core API receives subscribe and unsubscribe events on it and sets email consent | Only for a location that has a mailing-list configuration | List credentials and the webhook signing secret on the location record in the Core database; one shared webhook secret in the environment | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L51-L71`, `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpWebhookCreate.ts:L97-L139`, `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L24-L77`. No email is sent through this provider by any analysed code (keyword search; see [26](26-notifier-pusher-and-horus-sms.md), section E) |
| Support tool for studio staff (18 Dec; read in the second pass) | Intercom | `glofox` (`notifier-pusher`, Intercom runtime); `gopkg` for locations created for a partner | The vendor's client library: a company record for a location, a user record for a staff member | Only users whose role is super-admin, admin, reception or trainer. Members are skipped | Credentials of the runtime; not read | `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L16-L40`, `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L667-L703`, `gopkg/pkg/clients/external/intercom/client.go:L55`, `glofox/.circleci/deployment-config/notifier-pusher-integrations-intercom/platform.tfvars:L5-L6`. CONFIRMED. Not a channel to members |
| Helpdesk for studios (18 Dec, second pass) | Zendesk | `api`; `gopkg` (Desk) | An organisation and a user record are created when a client is created; later only administrators are added | Configuration is read in the production environment only | A configuration file in the Core API; not opened | `api/app/Controller/Component/ZendeskComponent.php:L28-L35`, `api/app/Glofox/Domain/Clients/Legacy/LegacyCreateClientHandler.php:L453-L459`, `gopkg/cmd/desk/usecases/studio/zendesk_org_creator.go:L36` |
| Document signing (18 Dec, second pass) | PandaDoc | `gopkg` (`electronic-agreements`) | HTTPS. Documents are created and sent with the provider's own emails switched off; the provider's webhooks arrive through a listener, a topic and a queue, and their signature is checked by the consumer | The location's document for the trigger: member signed in, or membership bought | An API key and a webhook secret as secret references per stage | `gopkg/cmd/electronic-agreements/drivers/document/pandadoc/document.go:L287-L292`, `gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L96-L126`, `gopkg/cmd/electronic-agreements/serverless.yml:L80-L82`, `gopkg/infra/configs/plat.json:L34` |
| Bot check on forms (18 Dec, second pass) | Google reCAPTCHA | `api` | Token verification over HTTPS behind one public route | Called only by that route; no form route requires it | Not read | `api/app/Config/routes/2.0/recaptcha.php:L5-L15`, `api/app/Glofox/Domain/Recaptcha/Http/RecaptchaVerificationController.php:L23-L32` |

Dependency versions: `communications/go.mod:L6` (Firebase), `communications/go.mod:L43` (apns2), `communications/go.mod:L47` (sendgrid-go), `communications/go.mod:L52` (twilio-go), `glofox/packages/notifier-pusher/package.json:L37-L48` (the Twilio and Intercom clients of `notifier-pusher`).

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
        HOR["horus"]
        NP["notifier-pusher"]
    end
    subgraph Providers
        TW["Twilio"]
        SG["SendGrid"]
        FCM["Firebase Cloud Messaging"]
        APNS["Apple APNs"]
        GS["GymSales<br/>another product"]
        MC["Mailing-list provider"]
    end
    SMS --> COMMS --> TW
    DESK --> TW
    EMAIL --> COMMS --> SG
    API -. "SMTP fallback" .-> SG
    PUSH --> COMMS --> PN
    PN --> FCM
    PN --> APNS
    SMS --> HOR --> NP
    NP -- "Twilio Notify" --> TW
    NP -. "list sync" .-> MC
    WA --> COMMS --> GS
    GS -- "WhatsApp" --> TW
```

## Twilio

**Account model.** One main account owns a sub-account per location. The sub-account SID and auth token are stored on the location's `message_configs` record and used for every send (`communications/cmd/communications/internal/model/configuration.go:L46-L54`, `communications/cmd/communications/internal/usecases/sendsms/service.go:L273-L292`). One corporate group in New Zealand is the exception: its locations share one account and short codes, set up by copying a fixed configuration (`communications/cmd/communications/internal/repo/configuration/repo.go:L132-L163`).

**What is created per location** (`communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L310-L434`):

| Sender setup | Created | When |
|---|---|---|
| Split | Two messaging services, one transactional and one marketing; optionally two Notify services. The Notify services are what the older Horus path sends through | Default |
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

**Where Twilio is called from.** Six places in the analysed repositories: `communications` (SMS send and provisioning), `gopkg` Desk (provisioning), `horus` (callback signature check only), the Core API (webhook only), `notifier-pusher` (SMS through Twilio Notify) and `gymsales` (WhatsApp). Two of them send SMS, with different Twilio products and different retry and refund behaviour; [26](26-notifier-pusher-and-horus-sms.md), section D.1, compares them side by side.

**An external deadline for Twilio Notify.** Twilio has announced an end-of-life date for Notify. The date and the source are in [26](26-notifier-pusher-and-horus-sms.md), section D.3. It is an external source, not repository evidence.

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

GymSales is a product of its own, not a messaging provider. For this path it is a bridge: it accepts the message on a partner API, applies the 24-hour session rule, sends through Twilio and stores the text. Callbacks from Twilio into GymSales are accepted without a signature check (`gymsales/app/services/external_whatsapp_callback.rb:L64-L74`). See [28](28-gymsales-side-of-whatsapp.md).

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
| Twilio sub-account auth tokens, second holder (18 Dec) | Returned in the answer of an internal `communications` route to any caller that holds the shared API key; `notifier-pusher` is one such caller | `communications/cmd/communications/internal/usecases/messageconfiguration/res.go:L11-L16`, `glofox/packages/notifier-pusher/src/Infra/Http/CommunicationsHttpClient.ts:L14-L28` |
| Default Twilio credentials of the `notifier-pusher` Twilio runtime (18 Dec) | Secret references in its deployment configuration | `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L62-L94` |
| Mailing-list credentials and webhook signing secret (18 Dec) | On the location record in the Core database. A shared webhook secret is also read from the environment by the Core API and by `notifier-pusher` | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L62-L67`, `glofox/packages/notifier-pusher/src/Infra/MongoDB/MongoDBBranchRepository.ts:L49-L68`, `api/app/Glofox/Domain/Webhooks/Providers/WebhooksServiceProvider.php:L15` |
| Twilio sub-accounts for WhatsApp numbers (18 Dec) | In GymSales, per WhatsApp number | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L115-L141` |
| Document provider API key and webhook secret (18 Dec, second pass) | Secret references per stage in the deployment file of the agreements service | `gopkg/cmd/electronic-agreements/serverless.yml:L80-L81` |
| Shared secret for online class links (18 Dec, second pass) | An environment variable of the Core API, handed to the link generator. The booking service for partners holds the same secret, and one of its debug log lines writes it ([14](14-security-and-compliance.md), S18) | `api/app/Glofox/Domain/Events/Providers/EventsServiceProvider.php:L57-L61`, `glofox/packages/booking-api/src/Domain/UseCase/CreateIntegrationBooking.ts:L210-L216` |

Whether the MongoDB fields are encrypted at rest is an infrastructure property and is not visible in code. The MongoDB clusters are not defined in the infrastructure repositories read on 18 December either ([24](24-messaging-infrastructure-and-alerting.md), section G).

## What was not found

| Capability | Status |
|---|---|
| A second provider for any channel, or failover between providers | NOT FOUND by a search of the first five repositories, and still not found after the added ones were read. SMS has two send implementations, but both use Twilio (Programmable Messaging in `communications`, Notify in `notifier-pusher`), and nothing switches between them on failure. WhatsApp reaches Twilio through GymSales. The Core API has a second route to the same email provider: it sends through SendGrid SMTP itself when publishing to `communications` fails ([04](04-email-deep-dive.md), section C.6) |
| A provider-neutral abstraction that would let a provider be swapped by configuration | PARTIALLY VERIFIED. `message_configs` has a `provider` field whose only value in code is Twilio (`communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L139-L153`). Email has a mailer interface with one implementation |
| Provider cost or usage reconciliation | NOT FOUND. Command-line jobs collect SMS metrics for reporting (see [13](13-observability-and-operations.md)) |
| Provider rate-limit handling (HTTP 429 back-off) | NOT FOUND. The `notifier-pusher` Twilio task treats every provider error the same way: log, report the failure to Horus, no retry (`glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L78-L84`) |
| The service behind `SMS_TRIGGERED` that actually calls Twilio for the Horus path | FOUND on 18 December 2026: the Twilio runtime of `notifier-pusher`. See [26](26-notifier-pusher-and-horus-sms.md) |
| A provider for voice calls, live chat, video calls or video hosting (18 Dec, second pass) | NOT FOUND by keyword search of the thirteen Glofox repositories; the vendor names searched are listed in section H of [30](30-chat-deep-dive.md), [31](31-voice-deep-dive.md) and [32](32-video-deep-dive.md). An online class sends the member a link to a live class link service whose code was not provided, so what carries the stream is unknown. An announcement may hold a YouTube address; nothing is uploaded or played by Glofox code |
