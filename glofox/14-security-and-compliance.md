# 14 — Security and compliance

Confidence for this document: CONFIRMED unless a row says otherwise.

**Scope and method.** This is a reading of source code. No exploitation, scanning or active security testing was attempted, and no endpoint was called. Findings are observations for the owning team to assess, not verified vulnerabilities.

**No compliance conclusion is drawn.** The presence of a control (a consent check, an unsubscribe header, a registration flow) does not show that the platform complies with GDPR, TCPA, CAN-SPAM, PECR or any other regulation. That judgement needs legal review, runtime evidence and process evidence that source code cannot provide.

**No secret values appear here.** Where source contains a sensitive value, the file and line are given and the value is not.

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

### Observations

| # | Observation | Evidence |
|---|---|---|
| A1 | In the platform environment the server-level "require a JWT" switch is **off** for `communications`, its consumer deployment and `communications-reports`. A route is protected only if it has its own role, branch, API-key or signature middleware. Any route registered without one is open at application level | `communications/.circleci/deployment-config/communications/platform.tfvars:L40`, `communications/.circleci/deployment-config/communications-reports/platform.tfvars:L23`, `communications/pkg/jwt/jwt.go:L251-L257` |
| A2 | The push delivery-log route `GET /v1/status_range/{branchID}/{startDate}/{endDate}` is registered with no authentication middleware. It returns message text and device tokens for a branch | `communications/cmd/push-notifications/usecases/notification/http.go:L29-L33`, `communications/cmd/push-notifications/domain/notification_entry.go:L24-L46` |
| A3 | Internal routes trust the caller completely: one key, no per-caller identity, no tenant check | `communications/pkg/http/middleware/authorization.go:L202-L223` |
| A4 | Queue commands carry no signature or caller identity. Whoever can publish to the commands topic can send as any location | `communications/cmd/communications/internal/usecases/sendsms/handler.go:L80-L101` |
| A5 | Staff group push lets the caller bypass consent with `overwriteMarketing=true`; nothing checks that the content is transactional | `communications/cmd/push-notifications/usecases/pushnotification/group_message_service.go:L81-L102` |
| A6 | The email "preview" route sends a real email to the selected users with a subject prefix | `communications/cmd/communications/internal/usecases/sendmail/apihandler.go:L87-L107` |

Whether A1 and A2 are reachable from the internet depends on the gateway and network rules in front of the services, which are not in these repositories.

## 2. Verification of inbound provider calls

| Inbound call | Verification | Evidence |
|---|---|---|
| SendGrid event webhook | ECDSA signature checked against each of four public keys | `communications/cmd/communications/internal/usecases/webhook/payload.go:L80-L135` |
| Twilio status, inbound and registration callbacks | Twilio request signature using the location's auth token | `communications/cmd/communications/internal/usecases/webhook/auth.go:L39-L117` |
| GymSales inbound WhatsApp | HMAC-SHA256 over timestamp and body, with a freshness window | `communications/pkg/http/middleware/hmac.go:L29-L70`, `communications/cmd/gk/middleware.go:L118-L128` |
| Horus Twilio callbacks | Twilio signature with the branch's sub-account token | `horus/app/src/messages/domain/twilio/twilioWebhookValidator.ts:L21-L39` |
| Core API Twilio webhook (older) | Shared secret in the query string | `api/app/Glofox/Domain/Webhooks/Http/Requests/TwilioWebhookRequest.php:L22-L25` |
| Email unsubscribe link | Signature in the URL; no login | `communications/cmd/communications/internal/signature/signature.go:L10-L29` |
| Mail-to unsubscribe | No authentication on the route; signature read from subject or body | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L177-L234` |

### Observations

| # | Observation | Evidence |
|---|---|---|
| W1 | Twilio signature validation is skipped whenever the environment name is anything other than `platform`. A mistyped or changed environment value in production would silently disable it | `communications/cmd/communications/internal/usecases/webhook/auth.go:L13-L16`, `communications/cmd/communications/internal/usecases/webhook/auth.go:L119-L129` |
| W2 | Two different settings carry the environment: one spelled `platform` (signature validation) and one spelled `plat` (SendGrid account selection). Both must be right for production behaviour | `communications/.circleci/deployment-config/communications/platform.tfvars:L32`, `communications/.circleci/deployment-config/communications/platform.tfvars:L58`, `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L192` |
| W3 | The SendGrid handler filters events first and returns 200 for a batch whose events are all filtered out, before any signature check. Nothing is processed in that case, so the effect is limited to an unauthenticated 200 | `communications/cmd/communications/internal/usecases/webhook/payload.go:L63-L78` |
| W4 | The unsubscribe signature covers only the user ID, never expires, and is identical in every email to that member. The comparison is a plain string comparison | `communications/cmd/communications/internal/signature/signature.go:L10-L29` |
| W5 | The older Core API Twilio webhook relies on a secret in the URL, which ends up in access logs and at the provider | `api/app/Glofox/Domain/Webhooks/Http/Requests/TwilioWebhookRequest.php:L22-L25` |
| W6 | The Core API consent validator for the older request format accepts a request as coming from Twilio or Mailchimp on the strength of its `User-Agent` header | `api/app/Glofox/Domain/Users/Validation/SetConsentValidator.php:L44-L55` |
| W7 | A `GET` on the `automations` unsubscribe link changes consent immediately | `automations/interfaces/web/src/main/java/com/glofox/automations/interfaces/web/controllers/UnsubscribeController.java:L14-L35` |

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

Account identifiers are not credentials, but they should be treated as internal information.

**Secrets handled at runtime in ways worth reviewing.**

| # | Observation | Evidence |
|---|---|---|
| S8 | Each location's Twilio sub-account auth token is stored in MongoDB and read as a plain string. Encryption at rest is an infrastructure property not visible in code | `communications/cmd/communications/internal/model/configuration.go:L46-L54` |
| S9 | The push event carries an `authKey` field. The consumer does not check it, and logs the whole event | `communications/cmd/push-notifications/usecases/pushnotification/mobile_notification_publish.go:L90-L98`, `communications/cmd/push-notifications/usecases/notification/consumer.go:L79-L88` |
| S10 | The Firebase service-account credential is written to a local file at start-up | `communications/cmd/push-notifications/main.go:L189-L204` |
| S11 | One certificate password is used for every APNs certificate | `communications/cmd/push-notifications/usecases/notification/consumer.go:L389-L395` |
| S12 | The password and salt that protect personal data in SendGrid custom arguments are shared between `automations` and `communications-reports` | `communications/cmd/communications-reports/internal/usecases/webhook/cipher.go:L23-L28`, `automations/src/main/resources/application.properties:L163-L164` |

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

### 4.3 At rest

See the personal data map in [11](11-data-storage-and-models.md). The points that matter most: message bodies are stored for SMS and staff email with no retention rule; recipient personal data is stored decrypted in the MySQL reporting schema; no erasure path was found.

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

## 6. Controls not found in the analysed repositories

| Control | Note |
|---|---|
| Quiet hours or time-of-day restrictions | Relevant to SMS and calls in several jurisdictions |
| Frequency caps | — |
| Rate limiting on public send APIs | May exist at the gateway |
| Retention periods and purge jobs for message content | Only the push feed has a stated TTL |
| Member erasure reaching communication stores | See [11](11-data-storage-and-models.md) |
| Classification of content as marketing or transactional | The sender declares it |
| Suppression lists for bounces and complaints | Events are stored for reporting only |
| Double opt-in | — |
| Age or sensitive-category checks | — |
| Audit log of who sent what | Partial: SMS transactions store the initiator; email stores four source types; push and WhatsApp store none |
| Field-level encryption of provider tokens | — |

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
