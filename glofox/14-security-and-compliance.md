# 14 — Security and compliance

Confidence for this document: CONFIRMED unless a row says otherwise.

**Scope and method.** This is a reading of source code. No exploitation, scanning or active security testing was attempted, and no endpoint was called. Findings are observations for the owning team to assess, not verified vulnerabilities.

**No compliance conclusion is drawn.** The presence of a control (a consent check, an unsubscribe header, a registration flow) does not show that the platform complies with GDPR, TCPA, CAN-SPAM, PECR or any other regulation. That judgement needs legal review, runtime evidence and process evidence that source code cannot provide.

**No secret values appear here.** Where source contains a sensitive value, the file and line are given and the value is not.

**Update, 18 December 2026.** Nine more repositories were read: infrastructure, gateways, `notifier-pusher`, `users`, `auth-v2`, `member-aggregate` and the WhatsApp path of `gymsales`. They answer the exposure question that the first version left open (section 1.1) and add observations A7 to A9, W8, S13 to S15 and P13 to P18. Every addition is marked with its date or its number.

**Second update, 18 December 2026.** A second pass read the agreement, online class, registration and support-tool paths ([30](30-chat-deep-dive.md), [32](32-video-deep-dive.md) and [33](33-forms-deep-dive.md)). It adds observations A10 to A12, W10 and S18, and four rows to section 4.2. As everywhere in this document, they are readings of code for the owners to assess. Nothing was called or tested.

## 1. Authentication and authorisation of APIs

| Surface | Mechanism | Evidence |
|---|---|---|
| `communications` public routes | Bearer JWT (HMAC family). If an `Authorization` header is present it must validate | `communications/pkg/jwt/jwt.go:L231-L262` |
| Role checks | Per-route middleware lists the allowed user types; Glofox staff tokens are always allowed | `communications/cmd/gk/middleware.go:L30-L90` |
| Tenant checks | Location in the URL or in the body must equal the branch in the token; Glofox staff bypass | `communications/pkg/http/middleware/authorization.go:L110-L195` |
| `communications` internal routes (`/communications-internal/…`) | One shared API key in the `X-Glofox-Api-Token` header, compared in constant time. An empty key is rejected when the routes are registered | `communications/pkg/http/middleware/authorization.go:L197-L223` |
| `push-notifications` | Its own JWT helper on device, feed and legacy send routes | `communications/cmd/push-notifications/main.go:L90-L93` |
| `communications-reports` insights | Branch check plus a permission or role check on every route | `communications/cmd/communications-reports/internal/usecases/insight/handler.go:L45-L61` |
| Horus | Three route groups: JWT, API key, and unauthenticated (Twilio callbacks with signature) | `horus/app/src/messages/routes/index.ts:L1-L16` |
| `automations` | Controllers under `v3/automations`; authentication not traced | PARTIALLY VERIFIED |
| `users`, `auth-v2`, `member-aggregate`, `audiences` (added 18 December 2026) | The same pattern as `communications`: public routes with location and role or permission middleware, internal routes with one API key | `auth-v2/cmd/auth-v2/main.go:L206-L253`, `member-aggregate/cmd/member-aggregate/api/users.go:L64-L107`, `member-aggregate/cmd/audiences/api/audiences.go:L66-L87` |
| GymSales partner API (added 18 December 2026) | A bearer token that must belong to an active external partner | `gymsales/app/controllers/concerns/bearer_token_authentication.rb:L10-L33` |

### Observations

| # | Observation | Evidence |
|---|---|---|
| A1 | In the platform environment the server-level "require a JWT" switch is **off** for `communications`, its consumer deployment and `communications-reports`. A route is protected only if it has its own role, branch, API-key or signature middleware. Any route registered without one is open at application level | `communications/.circleci/deployment-config/communications/platform.tfvars:L40`, `communications/.circleci/deployment-config/communications-reports/platform.tfvars:L23`, `communications/pkg/jwt/jwt.go:L251-L257` |
| A2 | The push delivery-log route `GET /v1/status_range/{branchID}/{startDate}/{endDate}` is registered with no authentication middleware. It returns message text and device tokens for a branch | `communications/cmd/push-notifications/usecases/notification/http.go:L29-L33`, `communications/cmd/push-notifications/domain/notification_entry.go:L24-L46` |
| A3 | Internal routes trust the caller completely: one key, no per-caller identity, no tenant check | `communications/pkg/http/middleware/authorization.go:L202-L223` |
| A4 | Queue commands carry no signature or caller identity. Whoever can publish to the commands topic can send as any location | `communications/cmd/communications/internal/usecases/sendsms/handler.go:L80-L101` |
| A5 | Staff group push lets the caller bypass consent with `overwriteMarketing=true`; nothing checks that the content is transactional | `communications/cmd/push-notifications/usecases/pushnotification/group_message_service.go:L81-L102` |
| A6 | The email "preview" route sends a real email to the selected users with a subject prefix | `communications/cmd/communications/internal/usecases/sendmail/apihandler.go:L87-L107` |

| A7 | An internal `communications` route returns a location's Twilio account identifier and **auth token** to any caller that holds the shared API key. `notifier-pusher` calls it for every SMS on the Horus path | `communications/cmd/communications/internal/usecases/messageconfiguration/handler.go:L59`, `communications/cmd/communications/internal/usecases/messageconfiguration/res.go:L11-L16`, `glofox/packages/notifier-pusher/src/Infra/Http/CommunicationsHttpClient.ts:L14-L28` |
| A8 | The public HTTP gateway in front of `communications` has no authorizer and its own public host name. The front door, which carries the web ACL, adds no origin header for that gateway, so by definition the gateway can be called directly | `gf-v3-infra/modules/http-api-gateway/main.tf:L48-L70`, `gf-app-infra/modules/frontend-s3/main.tf:L184-L196` |
| A9 | The internal routes accept one key (A3), so every caller must hold the same value. Two more callers were found: `users`, whose deployment reads the key from a secret path labelled as shared, and `notifier-pusher` | `users/.circleci/deployment-config/users/platform.tfvars:L113`, `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L89-L90` |

A7 to A9 were added on 18 December 2026.

| # | Observation | Evidence |
|---|---|---|
| A10 | The link in an agreement signature email names the member, the location and the document, and carries no token or signature. The Core API route behind it is on the public list and its request class reads nothing but those values. It redirects to an agreement viewer or to the document provider's page for that member's agreement. What those pages ask of the visitor was not visible | `api/app/Glofox/Domain/ElectronicAgreements/Services/AgreementRedirectUrlGenerator.php:L31-L38`, `api/app/Glofox/Domain/ElectronicAgreements/Http/RedirectToAgreementRequest.php:L10-L33`, `api/app/Config/routes/2.2/electronic_agreements.php:L103-L113`, `api/app/Glofox/Http/Requests/Middlewares/AllowPublicRoutes.php:L46-L48` |
| A11 | The join link of an online class is protected by a SHA-256 hash of the class identifier, the member identifier and one shared secret. The hash has no expiry and no random part, so the same link is produced every time and stays valid as long as the receiving service accepts it. That service was not provided. The same formula is written in four places, in the Core API and in the booking service for partners, so both hold the secret | `api/app/Glofox/Domain/Events/Generators/OnlineEventUrlGenerator.php:L46-L51`, `api/app/Glofox/Domain/Events/Providers/EventsServiceProvider.php:L57-L61`, `glofox/packages/booking-api/src/Domain/UseCase/CreateIntegrationBooking.ts:L210-L216` |
| A12 | The bot check for forms is a separate public route. The registration and lead routes do not ask for its result, so it stops only a client that chooses to call it. PARTIALLY VERIFIED: the front ends were not analysed | `api/app/Config/routes/2.0/recaptcha.php:L5-L15`, `api/app/Glofox/Domain/Recaptcha/Http/RecaptchaVerificationController.php:L23-L32` |

A10 to A12 were added in the second pass of 18 December 2026. See section F of [32](32-video-deep-dive.md) and of [33](33-forms-deep-dive.md).

### 1.1 What the gateways expose

*Added on 18 December 2026.* The first version said that whether A1 and A2 are reachable from the internet depends on gateway rules that were not available. They were read; the detail is in [25](25-gateway-routing-and-exposure.md).

| Question | Answer from the gateway definitions | Evidence |
|---|---|---|
| Is A1 reachable? | Yes for everything under `/communications/v1/` and `/communications/v2/`: both prefixes are published as catch-all routes with no gateway authorizer. A route registered under them without its own middleware would be open to the internet | `gf-v3-infra/modules/http-api-gateway/main.tf:L533-L572` |
| Is A2 reachable? | No route for the status path exists in either gateway layer. By these definitions it is reachable only inside the private network | Keyword search of `gf-v3-infra` and `gf-routing-infra` |
| Are the internal prefixes published? | No. None of `communications-internal`, `internal-auth-v2-api`, `internal-member-aggregate-api` or `internal-audiences-api` has a route | The same search |
| Does any gateway authenticate a user? | No. The routing gateways check only that a request came through the front door | `gf-routing-infra/modules/http-apigw-authorizer/lambda/origin-authorizer/index.js:L1-L41` |
| Is there rate limiting at the gateway? | One default throttle per gateway stage. Nothing per route or per tenant | `gf-v3-infra/modules/http-api-gateway/main.tf:L77-L80`, `gf-routing-infra/modules/http-apigw/main.tf:L81-L84` |

These are readings of definitions. No request was sent to confirm them.

## 2. Verification of inbound provider calls

| Inbound call | Verification | Evidence |
|---|---|---|
| SendGrid event webhook | ECDSA signature checked against each of four public keys | `communications/cmd/communications/internal/usecases/webhook/payload.go:L80-L135` |
| Twilio status, inbound and registration callbacks | Twilio request signature using the location's auth token | `communications/cmd/communications/internal/usecases/webhook/auth.go:L39-L117` |
| GymSales inbound WhatsApp | HMAC-SHA256 over timestamp and body, with a freshness window | `communications/pkg/http/middleware/hmac.go:L29-L70`, `communications/cmd/gk/middleware.go:L118-L128` |
| Horus Twilio callbacks | Twilio signature with the branch's sub-account token | `horus/app/src/messages/domain/twilio/twilioWebhookValidator.ts:L21-L39` |
| Core API Twilio webhook (older) | Shared secret in the query string | `api/app/Glofox/Domain/Webhooks/Http/Requests/TwilioWebhookRequest.php:L22-L25` |
| Mailing-list provider webhook to the Core API (added 18 December 2026) | For a list with a stored signing secret: HMAC-SHA256 over a timestamp and the body, within 300 seconds. For a list without one: a shared secret in the query string. A GET is accepted without either and changes nothing | `api/app/Glofox/Domain/Webhooks/Http/Requests/MailchimpWebhookRequest.php:L38-L82`, `api/app/Glofox/Domain/Webhooks/Services/MailchimpWebhookSignatureVerifier.php:L13-L50` |
| Email unsubscribe link | Signature in the URL; no login | `communications/cmd/communications/internal/signature/signature.go:L10-L29` |
| Mail-to unsubscribe | No authentication on the route; signature read from subject or body | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L177-L234` |
| Twilio callbacks to GymSales for WhatsApp (added 18 December 2026) | **None.** The signature check is written and commented out | `gymsales/app/services/external_whatsapp_callback.rb:L64-L74` |
| GymSales to Glofox, inbound and status (added 18 December 2026) | HMAC-SHA256 over timestamp and body, signed by GymSales | `gymsales/app/lib/integrations/glofox/request_signature.rb:L7-L9` |
| `notifier-pusher` to GymSales member sync (added 18 December 2026) | HMAC-SHA256 of the body with a per-partner salt. A missing salt only logs a warning and the request is sent unsigned | `glofox/packages/notifier-pusher/src/Infra/Http/GymSalesHttpClient.ts:L17-L40` |

### Observations

| # | Observation | Evidence |
|---|---|---|
| W1 | Twilio signature validation is skipped whenever the environment name is anything other than `platform`. A mistyped or changed environment value in production would silently disable it | `communications/cmd/communications/internal/usecases/webhook/auth.go:L13-L16`, `communications/cmd/communications/internal/usecases/webhook/auth.go:L119-L129` |
| W2 | Two different settings carry the environment: one spelled `platform` (signature validation) and one spelled `plat` (SendGrid account selection). Both must be right for production behaviour | `communications/.circleci/deployment-config/communications/platform.tfvars:L32`, `communications/.circleci/deployment-config/communications/platform.tfvars:L58`, `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L192` |
| W3 | The SendGrid handler filters events first and returns 200 for a batch whose events are all filtered out, before any signature check. Nothing is processed in that case, so the effect is limited to an unauthenticated 200 | `communications/cmd/communications/internal/usecases/webhook/payload.go:L63-L78` |
| W4 | The unsubscribe signature covers only the user ID, never expires, and is identical in every email to that member. The comparison is a plain string comparison | `communications/cmd/communications/internal/signature/signature.go:L10-L29` |
| W5 | The older Core API Twilio webhook relies on a secret in the URL, which ends up in access logs and at the provider | `api/app/Glofox/Domain/Webhooks/Http/Requests/TwilioWebhookRequest.php:L22-L25` |
| W6 | The Core API consent validator for the older request format accepts a request as coming from Twilio or Mailchimp on the strength of its `User-Agent` header | `api/app/Glofox/Domain/Users/Validation/SetConsentValidator.php:L44-L55` |
| W9 | The mailing-list webhook falls back to a shared secret in the URL for any list that has no stored signing secret, and `notifier-pusher` still registers the address with that secret unless a feature flag is on for the location. A request that passes switches email consent on or off for every member matched by email address on that list (added 18 December 2026; not tested) | `api/app/Glofox/Domain/Webhooks/Http/Requests/MailchimpWebhookRequest.php:L51-L62`, `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpWebhookCreate.ts:L97-L109`, `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L41-L74` |
| W7 | A `GET` on the `automations` unsubscribe link changes consent immediately | `automations/interfaces/web/src/main/java/com/glofox/automations/interfaces/web/controllers/UnsubscribeController.java:L14-L35` |
| W8 | On the WhatsApp path, GymSales accepts Twilio callbacks without validating the provider's signature. An inbound message is read again from Twilio before it is stored, which limits forgery there. A status callback is applied as received, and a status can be forwarded to Glofox (added 18 December 2026; not tested) | `gymsales/app/services/external_whatsapp_callback.rb:L20-L27`, `gymsales/app/workers/external_whatsapp/twilio_post_processing_worker.rb:L16-L32`, `gymsales/app/workers/external_incoming_whatsapp_worker.rb:L51-L57` |
| W10 (second pass, 18 Dec) | The webhook listener in `gopkg` accepts a call for any integration name and publishes it as an event without checking it. Each consumer must verify for itself. The agreements service verifies the document provider's signature; it also keeps an older direct route for the provider, marked as deprecated | `gopkg/cmd/webhooks/usecases/listener.go:L62-L97`, `gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L120-L126`, `gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L253-L258` |

## 3. Secrets and sensitive constants

**Design.** Secrets are supplied as environment variables whose values come from a secrets manager; deployment variable files hold the secret's path, not its value (`communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L113-L140`).

**Sensitive values that are in the repositories.** Values are deliberately not reproduced.

| # | What | Where |
|---|---|---|
| S1 | Twilio account and resource identifiers for one corporate group's shared account | `communications/cmd/communications/internal/repo/configuration/repo.go:L24-L30`, `communications/cmd/communications/internal/model/sms.go:L19` |
| S2 | A Twilio parent account identifier in an operations script and its README | `communications/cmd/communications/commands/update-twilio-subaccount-status/README.md:L7` |
| S3 | A default salt for unsubscribe signatures, used unless configuration overrides it | `communications/cmd/communications/internal/signature/signature.go:L10` |
| S4 | Customer-specific sender mailbox addresses | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L26-L39` |
| S5 | Slack channel identifiers | `communications/cmd/gk/slack/publisher.go:L11-L15` |
| S6 | An Azure OpenAI endpoint host | `communications/cmd/communications/internal/azureopenai/client.go:L17` |
| S7 | Cloud account number and database host names in deployment variable files | `communications/.circleci/deployment-config/push-notifications/platform.tfvars:L57-L73` |
| S7b | A code-quality badge token embedded in a README link | `api/README.md:L18` |
| S13 | Slack incoming-webhook addresses, in plain text, in the alarm repository's variable files for all three environments (added 18 December 2026). Anyone who can read them can post to those channels | `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/platform.tfvars:L7-L27` |
| S14 | The address of the topic-archive endpoint and an unused database hook address (added 18 December 2026) | `gf-app-infra/modules.tf:L455-L462`, `gf-app-infra/configs/platform.tfvars:L113` |
| S15 | Internal host names, cloud account numbers and queue addresses in the deployment variable files of `notifier-pusher`, `users`, `auth-v2` and `member-aggregate` (added 18 December 2026) | `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L21-L60`, `member-aggregate/.circleci/deployment-config/member-aggregate/platform.tfvars:L45-L53` |

Account identifiers are not credentials, but they should be treated as internal information.

**Secrets handled at runtime in ways worth reviewing.**

| # | Observation | Evidence |
|---|---|---|
| S8 | Each location's Twilio sub-account auth token is stored in MongoDB and read as a plain string. Encryption at rest is an infrastructure property not visible in code | `communications/cmd/communications/internal/model/configuration.go:L46-L54` |
| S9 | The push event carries an `authKey` field. The consumer does not check it, and logs the whole event | `communications/cmd/push-notifications/usecases/pushnotification/mobile_notification_publish.go:L90-L98`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L79-L88` |
| S10 | The Firebase service-account credential is written to a local file at start-up | `communications/cmd/push-notifications/main.go:L189-L204` |
| S11 | One certificate password is used for every APNs certificate | `communications/cmd/push-notifications/usecases/notification/consumer.go:L389-L395` |
| S12 | The password and salt that protect personal data in SendGrid custom arguments are shared between `automations` and `communications-reports` | `communications/cmd/communications-reports/internal/usecases/webhook/cipher.go:L23-L28`, `automations/src/main/resources/application.properties:L163-L164` |
| S16 | A location's mailing-list API key is stored on the location record in the Core database and read by `notifier-pusher` (added 18 December 2026) | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L62-L67` |
| S17 | A sign-in code or a password-reset link with its token is part of an email command. In production the command topic is archived to an endpoint whose retention is unknown (added 18 December 2026; PARTIALLY VERIFIED, see [24](24-messaging-infrastructure-and-alerting.md), section F) | `auth-v2/cmd/auth-v2/usecase/mfa/mfa.go:L79-L97`, `users/cmd/users/internal/notifications/internal/mapper/password_reset.go:L23-L27`, `gf-app-infra/modules.tf:L2364-L2372` |
| S18 (second pass, 18 Dec) | A debug log line in the booking service for partners writes the text that is hashed for an online class link: the class, the member and the shared secret. The production deployment file sets the log level to info and the development one to debug, so by those files the line is written in development only. Whether the environments share one secret was not visible | `glofox/packages/booking-api/src/API/Controller/GympassWebhookController.ts:L269`, `glofox/.circleci/deployment-config/booking-api/platform.tfvars:L19`, `glofox/.circleci/deployment-config/booking-api/development.tfvars:L19` |

## 4. Personal data

### 4.1 In logs and traces

Logs and traces usually have wider access and longer retention than databases. These lines write personal data or message content into them.

| # | What is written | Evidence |
|---|---|---|
| P1 | Staff member record returned by the Core API, as a raw body and as a full structure dump | `communications/cmd/communications/internal/member/client.go:L206-L216` |
| P2 | Twilio request and response as trace attributes: recipient phone number and message text | `communications/cmd/communications/internal/twilio/sms.go:L64-L65` |
| P3 | Sender phone number when an inbound SMS is discarded | `communications/cmd/communications/internal/usecases/webhook/handler.go:L351` |
| P4 | Raw HTTP request and email body on the mail-to unsubscribe route; the unsubscribe signature as a trace attribute | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L181`, `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L203-L223` |
| P5 | The whole SendGrid event, including recipient email, in `communications-reports` | `communications/cmd/communications-reports/internal/usecases/webhook/handler.go:L96` |
| P6 | Device registration structure (push token, user, location) | `communications/cmd/push-notifications/usecases/device/service.go:L28` |
| P7 | The whole push event (message text, device tokens, user IDs), the device tokens as a trace attribute, and the full delivery log after each send | `communications/cmd/push-notifications/usecases/notification/consumer.go:L79-L88`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L145`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L353` |
| P8 | SendGrid response body after each send | `communications/cmd/communications/internal/sendgrid/client.go:L66-L76` |
| P9 | Twilio callback body in Horus | `horus/app/src/messages/routes/nonAuthenticated/messageReports.ts:L70` |
| P10 | Recipient email address when the Core API publishes a to-address email | `api/app/Glofox/Domain/Communications/Services/SendEmailToAddressPublisher.php:L50` |
| P11 | The full email command, including HTML body, added to the trace by `automations` | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java:L62-L64` |
| P13 | Every event that `notifier-pusher` triage re-publishes, at information level. Consent content is removed; everything else stays. For an SMS event that is the phone numbers and the message text (added 18 December 2026) | `glofox/packages/notifier-pusher/src/Domain/Publisher/TriageEventPublisher.ts:L13-L35`, `glofox/packages/notifier-pusher/src/Domain/Task/TriageIntegrationForwarder.ts:L36` |
| P14 | The whole member record that `notifier-pusher` sends to GymSales, and the Twilio Notify response (added 18 December 2026) | `glofox/packages/notifier-pusher/src/Domain/Task/GymSalesUserNotify.ts:L101-L106`, `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L77` |
| P15 | Member email addresses during the mailing-list sync, and the provider's response for each member (added 18 December 2026) | `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L180-L182`, `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L73` |
| P16 | The whole device-registration event in `users` (added 18 December 2026) | `users/cmd/users/internal/device/internal/handler/handler.go:L29` |
| P17 | The last four characters of integrator tokens, the caller address and the path, in the origin authorizer of the routing gateways (added 18 December 2026) | `gf-routing-infra/modules/http-apigw-authorizer/lambda/origin-authorizer/index.js:L13-L27` |
| P18 | The recipient's phone number as extra data in an error report when Twilio rejects a WhatsApp message in GymSales (added 18 December 2026) | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L157-L166` |
| P12 | Whole internal and inbound event payloads logged by the `automations` queue listeners, and event bodies added to the trace | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/EventBasedTriggerEventListener.java:L62`, `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/BaseEventListener.java:L109`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/events/SQSPublisher.java:L153-L156` |

### 4.2 Sent to third parties

| Recipient | Data | Evidence |
|---|---|---|
| Twilio | Phone number, message text | `communications/cmd/communications/internal/twilio/sms.go:L58-L74` |
| SendGrid | Email address, name, message content, attachments, and `context_data` as custom arguments. Name, phone and IP inside it are encrypted by `automations` (AES in CBC mode with a PBKDF2-derived key) | `communications/cmd/communications/internal/sendgrid/mailer.go:L43-L77`, `communications/cmd/communications-reports/internal/usecases/webhook/cipher.go:L30-L67` |
| Google (FCM), Apple (APNs) | Device token, location name, message text | [05](05-push-notifications-deep-dive.md) |
| GymSales | Phone number, user ID, location ID, message content | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L423-L449` |
| Azure OpenAI | Message text submitted for moderation | `communications/cmd/communications/internal/azureopenai/client.go:L17` |
| BeeFree | Email design JSON | `communications/cmd/communications/internal/beefree/client.go:L39-L48` |
| Honeycomb, Sentry | Whatever is in traces and error reports, including the items in 4.1 | `communications/cmd/communications/config/config.yaml:L12-L24` |
| Slack, Notion, a shared spreadsheet | Alert text and metrics exported by scripts | [13](13-observability-and-operations.md) |
| Twilio Notify (added 18 December 2026) | Phone numbers and message text, from `notifier-pusher` on the Horus path | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72` |
| Twilio, through GymSales, for WhatsApp (added 18 December 2026) | Phone number and message content | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L65-L96` |
| A mailing-list provider (added 18 December 2026) | Email address, first and last name, subscription status, for locations that configured it | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L62-L71` |
| GymSales member sync (added 18 December 2026) | The whole member record, for locations whose namespace has a GymSales partner entry | `glofox/packages/notifier-pusher/src/Domain/Task/GymSalesUserNotify.ts:L99-L108` |
| Partner webhooks (added 18 December 2026) | Whatever event types a partner subscribed to, which can include consent changes and push events | `glofox/packages/notifier-pusher/src/Domain/Task/TriageV2GenericWebhookForwarder.ts:L244-L264` |
| The topic-archive endpoint (added 18 December 2026) | Every message on 45 topics in production, command topics included | `gf-app-infra/modules.tf:L450-L462`, `gf-app-infra/configs/platform.tfvars:L112` |
| A document signing provider (second pass, 18 December 2026) | The member's first name, last name and email address, with the agreement | `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L290-L304`, `gopkg/cmd/electronic-agreements/drivers/document/pandadoc/document.go:L287-L296` |
| A support tool for studio staff (second pass, 18 December 2026) | **Staff**, not members: email, phone, name, role; and the location's name, website, city and country | `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L64-L82`, `glofox/packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts:L101-L112` |
| A helpdesk for studios (second pass, 18 December 2026) | The location as an organisation and its administrators as users, in the production environment | `api/app/Glofox/Domain/Clients/Legacy/LegacyCreateClientHandler.php:L453-L459`, `api/app/Controller/UsersController.php:L2388-L2394` |
| A booking partner (second pass, 18 December 2026) | The member's join link for an online class, when the booking came through that partner | `glofox/packages/notifier-pusher/src/Domain/Task/GympassBookingConfirm.ts:L69-L79` |

### 4.3 At rest

See the personal data map in [11](11-data-storage-and-models.md). The points that matter most: message bodies are stored for SMS and staff email with no retention rule; recipient personal data is stored decrypted in the MySQL reporting schema; no erasure path was found.

Added on 18 December 2026: three more stores hold member data outside the Core and Communications databases. WhatsApp message text and phone numbers are kept in a GymSales table with no clean-up found (`gymsales/db/schema.rb:L984-L1006`). A copy of member contact details and consent flags sits behind `member-aggregate` (`member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L173-L188`). The topic archive holds command payloads. The reporting database is defined with storage encryption on and is not publicly accessible (`gf-app-infra/modules.tf:L2034`, `gf-app-infra/modules.tf:L2063`).

## 5. Controls present in code

Listed so they can be mapped to requirements. Presence is not proof of adequacy.

| Control | Where | Evidence |
|---|---|---|
| Consent check before marketing sends | All four channels, with differences | [07](07-consent-management-deep-dive.md), section C.2 |
| Second consent check in `automations` that fails closed | Before publishing | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/consent/MessagingConsentChecker.java:L58-L74` |
| Consent history with IP, actor and source | Non-default schemas | `communications/cmd/communications/internal/model/user_consent_history.go:L9-L27` |
| Regional consent schemas with stored consent wording | By country | `communications/cmd/communications/internal/usecases/consent/service.go:L132-L139` |
| `List-Unsubscribe` and one-click headers on marketing email | `communications` | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L305-L318` |
| Opt-out and opt-in keywords for SMS and WhatsApp | `communications` | `communications/cmd/communications/internal/model/sms.go:L22-L25` |
| Opt-out wording appended to SMS | `communications`, Horus | `communications/cmd/communications/internal/repo/send_sms/repo.go:L71-L89` |
| Sender registration flows: toll-free verification, A2P brand and campaign, UK and AU regulatory bundles, alpha sender | `communications`, `gopkg` | [03](03-sms-deep-dive.md) |
| Blocked recipient domains for email | `communications` | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L334-L357` |
| Data-leak validation before the Core API publishes an email | `api` | `api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L43-L55` |
| Content moderation call, behind a feature flag | `communications`, `api` | `api/app/Glofox/Domain/Communications/Services/CommunicationsClient.php:L91-L126` |
| Phone number validation against the location's country | `communications` | `communications/cmd/communications/internal/usecases/sendsms/service.go:L339-L348` |
| Non-production email goes through a test SendGrid sub-user | `communications` | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L192` |
| Quiet hours for event-driven automations: fixed at 09:00 to 20:00 location time, switched on per trigger | `automations` | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L237-L260` |
| Limit on the recipients of one workflow trigger run | `automations` | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/TargetLimitManager.java:L18-L27` |
| Guard against messaging a recipient twice from the same trigger or campaign message | `automations` | [23](23-automations-send-decisions.md), section H |
| Request limit on password-reset email: ten per member in 24 hours (added 18 December 2026) | `users` | `users/cmd/users/internal/passwordreset/internal/ratelimit/limiter.go:L12-L15` |
| Configurable limit on second-factor sign-in attempts, and so on sign-in code emails (added 18 December 2026) | Login service | `glofox/packages/auth/src/Domain/UseCase/SecondFactorAuthLogin.ts:L64-L75` |
| WhatsApp 24-hour session rule for free text (added 18 December 2026) | GymSales | `gymsales/app/models/external_whatsapp.rb:L83-L86` |
| A consent notice before the first WhatsApp message to a new recipient (added 18 December 2026) | GymSales | `gymsales/app/models/external_whatsapp.rb:L135-L172` |
| Web ACL on the front door, and an origin check on the routing gateways (added 18 December 2026) | Infrastructure | `gf-app-infra/modules/frontend-s3/main.tf:L67`, `gf-routing-infra/modules/http-apigw/main.tf:L98-L108` |
| Seven-day expiry of stored email attachments (added 18 December 2026) | Infrastructure | `gf-app-infra/modules.tf:L2710-L2718` |
| Signature check on document provider webhooks before an agreement is changed (second pass, 18 December 2026) | Agreements service in `gopkg` | `gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L120-L126` |
| Signature check on the topic message that reports an agreement's new state (second pass, 18 December 2026) | `api` | `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L326-L338` |
| The document provider is told not to email members, so agreement emails come from one sender (second pass, 18 December 2026) | Agreements service in `gopkg` | `gopkg/cmd/electronic-agreements/drivers/document/pandadoc/document.go:L287-L292`, `gopkg/infra/configs/plat.json:L34` |
| Marketing entries are left out of the in-app feed for a member who has not opted in (second pass, 18 December 2026) | `api` | `api/app/Glofox/Domain/Notifications/Http/NotificationsController.php:L66-L68` |

## 6. Controls not found in the analysed repositories

| Control | Note |
|---|---|
| Quiet hours or time-of-day restrictions for staff sends, campaigns and scheduled triggers | Relevant to SMS and calls in several jurisdictions. Only instant event triggers in `automations` can be held; see section 5 |
| Frequency caps across triggers and channels | Each trigger avoids repeating itself to one person, but nothing limits the total a person receives |
| Rate limiting on public send APIs | The gateways have one default throttle per stage and nothing per route or tenant (read on 18 December 2026; see section 1.1) |
| Retention periods and purge jobs for message content | Only the push feed has a stated TTL. Stored email attachments expire after seven days by a storage rule |
| Member erasure reaching communication stores | See [11](11-data-storage-and-models.md) |
| Classification of content as marketing or transactional | The sender declares it |
| Suppression lists for bounces and complaints | Events are stored for reporting only |
| Double opt-in | — |
| Age or sensitive-category checks | — |
| Audit log of who sent what | Partial: SMS transactions store the initiator; email stores four source types; push and WhatsApp store none |
| Field-level encryption of provider tokens | — |
| An alarm on every dead-letter queue (added 18 December 2026) | Three `communications` queues and all `notifier-pusher` queues have none in the alarm repository. See [24](24-messaging-infrastructure-and-alerting.md) |
| Provider signature validation on the GymSales WhatsApp callbacks (added 18 December 2026) | Written and commented out. See W8 |
| Consent check at send time on the Horus SMS path (added 18 December 2026) | The check runs in Horus before publishing; the sender does not repeat it. See [26](26-notifier-pusher-and-horus-sms.md) |

## 7. Suggested order of review

Ordered by how directly each could expose data or send unwanted messages, based on code alone.

1. A2: unauthenticated push delivery-log route.
2. S9 and P7: push events and device tokens in logs; `authKey` in events.
3. P1, P2, P11: personal data and message content in logs and traces.
4. W1, W2: environment-name dependence of webhook signature validation.
5. W4, W7: unsubscribe link signature scope and `GET` side effects.
6. W6 and the consent requester rules in [07](07-consent-management-deep-dive.md).
7. S8: provider tokens in MongoDB.
8. Section 6 as a gap list for the shared platform.

Added on 18 December 2026, to be placed in the list by the owners:

- A7 and A9: an internal route that hands out Twilio auth tokens, behind a key shared by several services.
- S17 and section 4.2: sign-in codes, reset links and message text in the archived command topic.
- A8: direct reachability of the public HTTP gateway.
- S13: Slack webhook addresses in a repository.
- P13 to P15: phone numbers, message text and email addresses in `notifier-pusher` logs.
- W8: unvalidated provider callbacks on the GymSales side of WhatsApp.

Added in the second pass of 18 December 2026, also to be placed by the owners:

- A10: an agreement link with no token on a public route.
- A11: an online class link whose protection never expires.
- W10: a webhook listener that leaves every check to its consumers.
- S18: a shared secret in a debug log line.

A2 moves down: by the gateway definitions the route is not published.
