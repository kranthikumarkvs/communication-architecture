# 04 — Email deep dive

Confidence for this document: CONFIRMED unless a row says otherwise.

**Update of 18 December 2026.** The services that start email from outside the first five repositories have now been read: `users` (password reset, new-member event) and `auth-v2` (sign-in code, verification code, password-changed notice). The priority queue has a publisher, and the queue definitions are known. The rows below are updated; the detail is in [27](27-users-auth-and-audience-services.md) and [24](24-messaging-infrastructure-and-alerting.md).

## A. Functional overview

**What it does.** Sends HTML email to members and staff of a location through SendGrid, adds unsubscribe mechanics to marketing mail, tracks delivery and engagement for campaign mail, and exposes insights to the dashboard.

**Who initiates it.**

| Initiator | Command | Typical use | Evidence |
|---|---|---|---|
| Staff in dashboard or pro app | `POST /communications/v1/emails/send` → `SendEmailV1` | One-off or bulk message to selected members | `communications/cmd/communications/internal/usecases/sendmail/apihandler.go:L32-L41` |
| Staff preview | `POST /communications/v1/emails/preview` → `SendEmailV1` | Sends a real email with a `{PREVIEW}` subject prefix | `communications/cmd/communications/internal/usecases/sendmail/processing/builder.go:L41-L52` |
| Automation workflow or campaign | `SendEmailV1`, sub-user type `CUSTOMER` | Marketing and lifecycle mail designed in BeeFree | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BeeFreeEmailActionExecutor.java:L93-L94` |
| Automation instant action | `SendEmailV1`, sub-user type `SYSTEM` | Today, the email a member receives after asking to cancel a membership or an add-on, with the location in copy ([33](33-forms-deep-dive.md), section B.6) | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/instant_actions/EmailInstantActionExecutor.java:L143-L144` |
| Core API transactional sender | `SendEmailV1`, `is_marketing=false` | Receipts, booking mail and other templates rendered by the monolith | `api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L86-L102` |
| Core API to an arbitrary address | `SEND_EMAIL_TO_ADDRESS` | Mail to someone who is not a member | `api/app/Glofox/Domain/Communications/Services/SendEmailToAddressPublisher.php:L29-L55` |
| `users` service | `SEND_EMAIL_FROM_TEMPLATE`, identifier `RESET_PASSWORD`, sub-user type `SYSTEM` | Password-reset email. The only template-by-identifier send found | `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L215-L242`, `communications/cmd/communications/internal/usecases/sendmail/from_template.go:L50-L106` |
| `users` service and Core API | Event `NEW_MEMBER_ADDED` on the general events topic | Welcome email and staff notification mail | `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L71-L94`, `api/app/Controller/UsersController.php:L4089-L4095`, `communications/cmd/communications/internal/usecases/newmemberadded/handler.go:L84` |
| `auth-v2` service | `SendEmailV1`, sub-user type `SYSTEM`, with the attribute `message_group` = `high-priority` | Sign-in code and account verification code. The only mail on the priority queue | `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48`, `auth-v2/cmd/auth-v2/usecase/verificationEmail/verification_email.go:L46-L79` |
| `auth-v2` service | `SendEmailV1`, sub-user type `SYSTEM`, no priority attribute | "Password has changed" notice | `auth-v2/cmd/auth-v2/usecase/notifications/send_change_password_notification.go:L56-L99` |

**Sub-user types.** Every command carries `sub_user_type`: `CUSTOMER` (mail on behalf of a location), `SYSTEM` (mail from the platform) or `TEST`. It drives the SendGrid account, the from-address and whether consent applies.

## B. Technical architecture

| Component | Role | Evidence |
|---|---|---|
| Send-mail API handler | Validates and hands to the processing service | `communications/cmd/communications/internal/usecases/sendmail/apihandler.go:L54-L107` |
| Processing service | Optional BeeFree JSON-to-HTML conversion, then one command per recipient | `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L54-L89` |
| Email consumer | Reads the standard queue, dispatches by event name | `communications/cmd/communications/internal/queue/emailconsumer.go:L75-L119` |
| Priority consumer | Reads the priority queue; enabled by a separate flag, which is on in production | `communications/cmd/communications/internal/queue/email_priority_consumer.go:L31-L63`, `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L40` |
| Send-mail handler | Orchestrates one send | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L76-L134` |
| Mail manager | Recipient lookup, consent, from and reply-to, headers, tokens | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L102-L221` |
| SendGrid mailer and client | Builds the v3 payload and posts it | `communications/cmd/communications/internal/sendgrid/mailer.go:L32-L77`, `communications/cmd/communications/internal/sendgrid/client.go:L38-L79` |
| Attachment client | S3 get, upload, delete | `communications/cmd/communications/internal/attachment/client.go:L32-L49` |
| To-address handler | Sends to a raw address, no member lookup | `communications/cmd/communications/internal/usecases/sendemailtoaddress/handler.go:L47-L94` |
| Webhook payload processor and service | Verifies and republishes SendGrid events | `communications/cmd/communications/internal/usecases/webhook/payload.go:L49-L91`, `communications/cmd/communications/internal/usecases/webhook/service.go:L52-L115` |
| `communications-reports` | Stores events in MySQL, serves insights | `communications/cmd/communications-reports/internal/usecases/webhook/handler.go:L43-L131` |
| Unsubscribe handler | Link, one-click and mail-to unsubscribe | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L48-L53` |

```mermaid
flowchart TB
    subgraph Initiators
        DASH["Dashboard"]
        AUTO["automations"]
        CORE["api"]
        USERS["users"]
        AUTHV2["auth-v2"]
    end
    subgraph communications
        EAPI["sendmail API handler"]
        PROC["processing service"]
        ECONS["email consumers<br/>standard, priority, to-address, new-member"]
        H["sendmail handler"]
        MM["mail manager"]
        MAILER["SendGrid mailer"]
        WH["webhook handler"]
        UNSUB["unsubscribe handler"]
    end
    BEE["BeeFree"]
    S3[("S3 attachments")]
    COREAPI["Core API"]
    SG["SendGrid"]
    MDB[("Communications DB<br/>email_messages")]
    REP["communications-reports"]
    MYSQL[("MySQL email_report")]

    DASH --> EAPI --> PROC --> BEE
    PROC --> TOPIC(["SNS commands topic"])
    AUTO --> TOPIC
    CORE --> TOPIC
    USERS --> TOPIC
    USERS -- "NEW_MEMBER_ADDED" --> EVT(["events topic"]) --> ECONS
    AUTHV2 -- "codes: high-priority" --> TOPIC
    TOPIC --> ECONS --> H --> MM --> COREAPI
    H --> S3
    H --> MAILER --> SG
    H --> MDB
    SG -. "event webhook" .-> WH --> WT(["SNS webhooks topic"]) --> REP --> MYSQL
    SG -. "inbound parse" .-> UNSUB --> COREAPI
```

## C. End-to-end workflow

### C.1 Staff send

| # | What happens | Evidence | On failure |
|---|---|---|---|
| 1 | Route needs a staff role and a matching branch | `communications/cmd/communications/internal/usecases/sendmail/apihandler.go:L33-L36` | 401 or 403 |
| 2 | If `content` is empty and `json_content` is present, BeeFree converts the design JSON to HTML; a light-only colour scheme is injected | `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L71-L77`, `communications/cmd/communications/internal/beefree/client.go:L39-L48` | HTTP 500 |
| 3 | One `SendEmailV1` per user ID, sub-user `CUSTOMER`, interaction `MANUAL_EMAIL`, subject cut to 255 UTF-16 units | `communications/cmd/communications/internal/usecases/sendmail/processing/strategy.go:L26-L49` | **Publish errors are logged and the request still returns 200**: `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L79-L88` |

This differs from SMS, where a publish failure returns an error. For email, a recipient whose command failed to publish is silently dropped.

### C.2 Consume and send

`Handler.Handle`, `communications/cmd/communications/internal/usecases/sendmail/handler.go:L76-L134`.

| # | Step | Evidence | Outcome on failure |
|---|---|---|---|
| 1 | Validate sub-user type | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L102-L107` | Error, retried |
| 2 | Look up the recipient as a member, then as staff | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L133-L153` | Not found: acknowledged, not sent. Other errors: retried |
| 3 | Reject blocked recipient domains (skipped for `TEST`) | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L334-L339` | Acknowledged, not sent (`communications/cmd/communications/internal/usecases/sendmail/handler.go:L87-L91`) |
| 4 | Decide whether to send (see C.3) | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L178-L191` | No: acknowledged |
| 5 | Choose from-address, from-name and reply-to | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L236-L303` | — |
| 6 | Add `List-Unsubscribe` headers for marketing mail | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L305-L318` | — |
| 7 | Replace tokens in subject, body and interaction description, unless the source type is `PREVIEW` | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L223-L234`, `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L392-L416` | Error, retried |
| 8 | Remove blocked domains from CC and BCC | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L341-L357` | — |
| 9 | Download attachments from S3 | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L136-L153` | Error, retried |
| 10 | Validate the request, pick the SendGrid key, post to `/v3/mail/send` | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L155-L183` | Store `FAILED` when the source type is persisted, return error, retried |
| 11 | Store the message when the source type is persisted | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L123-L129` | Logged only |
| 12 | Delete attachments from S3; write an interaction | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L131-L132` | Logged only |

### C.3 The consent decision for email

```mermaid
flowchart TD
    A{"Recipient is a member?"} -- "no, staff" --> S{"Staff active?"}
    S -- yes --> SEND["Send"]
    S -- no --> SKIP["Skip"]
    A -- yes --> B{"sub_user_type is SYSTEM?"}
    B -- yes --> SEND
    B -- no --> C{"is_marketing?"}
    C -- no --> SEND
    C -- yes --> D{"Member active?"}
    D -- no --> SKIP
    D -- yes --> E{"consent.email.active set?"}
    E -- yes --> F{"value true?"}
    F -- yes --> SEND
    F -- no --> SKIP
    E -- no --> G{"receive_marketing true?"}
    G -- yes --> SEND
    G -- "no or unset" --> SKIP
```

Evidence: `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L178-L187`, `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L320-L326`, `communications/cmd/communications/internal/model/member.go:L168-L200`.

Two consequences:

- Transactional mail to a member is sent without checking consent **or** whether the member is active. The monolith checks activity before it publishes (`api/app/Glofox/Domain/Transactional/Sender.php:L60-L62`); other publishers are not guaranteed to.
- Email consent is read from the Core API member record, not from the schema-based consent service used by SMS and WhatsApp.

### C.4 Which SendGrid account and sender

| Condition | API key used | From address |
|---|---|---|
| Environment is not `plat`, or sub-user is `TEST` | Test sub-user | Test address |
| Sub-user `SYSTEM` | System sub-user | Platform no-reply address, from-name "ABC Glofox" |
| Sub-user `CUSTOMER`, location belongs to one of three hardcoded corporate IDs | That corporate group's own sub-user | That group's own address on its own domain |
| Sub-user `CUSTOMER`, any other location | Shared customer sub-user | Shared platform address; from-name is the location name |

Evidence: key selection `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210`; addresses `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L20-L40` and `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L236-L272`.

`is_marketing` plays no part in choosing the account. One of the three corporate IDs is a placeholder with a TODO comment saying it is on hold (`communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L34-L36`).

Reply-to: when `use_default_reply_to` is true, replies go to the addresses supplied in the command or to the location's email; otherwise a no-reply sender is used (`communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L274-L303`).

### C.5 Delivery and engagement events

| # | Step | Evidence |
|---|---|---|
| 1 | Every send attaches `context_data` as a SendGrid custom argument | `communications/cmd/communications/internal/model/mail.go:L76-L78` |
| 2 | SendGrid posts event batches to `/communications/v2/webhook-handlers/sendgrid` | `communications/cmd/communications/internal/usecases/webhook/handler.go:L107` |
| 3 | Events are kept only if `context_data.origin` is `CAMPAIGN` and `context_data.environment` matches this environment | `communications/cmd/communications/internal/usecases/webhook/service.go:L106-L115` |
| 4 | Duplicates inside the batch are dropped by `sg_event_id` | `communications/cmd/communications/internal/usecases/webhook/payload.go:L63-L73` |
| 5 | The batch signature is verified against each of four configured public keys | `communications/cmd/communications/internal/usecases/webhook/payload.go:L80-L91`, `communications/cmd/communications/init.go:L394-L401` |
| 6 | Each event is published to the webhooks topic | `communications/cmd/communications/internal/usecases/webhook/service.go:L66-L101` |
| 7 | `communications-reports` consumes, decrypts PII fields, and stores delivery events (`DELIVERED`, `BOUNCE`, `DEFERRED`, `DROPPED`) or engagement events (`CLICK`, `OPEN`, `SPAMREPORT`), skipping event IDs already stored | `communications/cmd/communications-reports/internal/usecases/webhook/handler.go:L60-L131`, `communications/cmd/communications-reports/migrations/1_initial_setup.up.sql:L2-L42` |
| 8 | Insights API serves metrics, drill-downs and time series per location and per headquarters location | `communications/cmd/communications-reports/internal/usecases/insight/handler.go:L45-L61` |

Consequences:

- Delivery tracking exists **only for campaign mail**. Staff sends, transactional mail and workflow mail are filtered out at step 3. The reports schema allows an origin of `WORKFLOW`, but the only publisher found drops those events.
- If every event in a batch is filtered out, the handler returns 200 before the signature is checked (`communications/cmd/communications/internal/usecases/webhook/payload.go:L75-L78`, `communications/cmd/communications/internal/usecases/webhook/handler.go:L872-L875`). Nothing is processed in that case.
- Bounces and spam reports are recorded for reporting. No code feeds them back into consent or a suppression list. Suppression is presumably left to SendGrid; that is not visible in code.

### C.6 Other entry points

**Template by identifier (`SEND_EMAIL_FROM_TEMPLATE`).** Accepted only when `meta.sourceType` is the users service. Loads the location's template override merged with the platform default, skips if disabled, renders with supplied variables, then follows the normal path: `communications/cmd/communications/internal/usecases/sendmail/from_template.go:L50-L116`. The one publisher found is the password-reset flow in `users`: identifier `RESET_PASSWORD`, three variables (location name, first name, reset link), at most ten requests per member in 24 hours, and no priority attribute, so it shares the standard queue with campaign mail (`users/cmd/users/internal/notifications/internal/wire/wire.go:L12-L21`, `users/cmd/users/internal/passwordreset/internal/ratelimit/limiter.go:L12-L15`, `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L215-L242`). See [27](27-users-auth-and-audience-services.md), section B.3.

**To a raw address (`SEND_EMAIL_TO_ADDRESS`).** No member lookup and no consent check. Key chosen from the from-address or its domain: `communications/cmd/communications/internal/usecases/sendemailtoaddress/handler.go:L162-L192`.

**New member added.** Consumes `NEW_MEMBER_ADDED`, prepares a welcome email and staff notification emails from templates, sends through the same handler: `communications/cmd/communications/internal/usecases/newmemberadded/handler.go:L84-L135`. Two publishers of the event were found: the Core API registration code and the `users` service (`api/app/Controller/UsersController.php:L4089-L4095`, `api/app/Glofox/Domain/Clients/Legacy/LegacyCreateClientHandler.php:L472-L477`, `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L71-L94`). In `users` a failed publish is only logged, so the welcome email is then never sent (`users/cmd/users/internal/notifications/service.go:L39-L52`). The queue this consumer reads, and its dead-letter queue, have no alarm in the alarm repository ([24](24-messaging-infrastructure-and-alerting.md), section H).

**Sign-in and verification codes (`auth-v2`).** `auth-v2` builds the HTML itself from its own template files, with subjects and text fixed in English, and publishes a finished `SendEmailV1` command. These emails do not use the template system, so a location cannot edit or translate them. The two code emails carry the priority attribute and travel through the priority queue; the "Password has changed" notice does not (`auth-v2/cmd/auth-v2/usecase/mfa/mfa.go:L69-L104`, `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L39-L42`, `auth-v2/cmd/auth-v2/usecase/notifications/send_change_password_notification.go:L56-L99`). See [27](27-users-auth-and-audience-services.md), section C.

**Monolith fallback.** `Transactional\Sender` publishes to `communications`. If that throws anything other than a data-leak exception, it reports to Sentry and sends directly through SendGrid SMTP: `api/app/Glofox/Domain/Transactional/Sender.php:L75-L101`. Mail sent this way bypasses everything in this document.

### C.7 Transactional messages the Core API starts

*Added on 17 December 2026. The first version described the common sender but did not list what feeds it.*

The Core API keeps its own catalogue of 22 transactional message identifiers (`api/app/Glofox/Domain/Transactional/Messages/Identifier.php:L35-L56`) and 20 listener classes that react to business events. Each listener loads the location's version of the message, fills in the variables, renders the template and hands the result to the sender described under "Monolith fallback" above.

| Business event | Listener | Message | Evidence |
|---|---|---|---|
| Membership purchased | `SendMembershipConfirmationMessage` | Membership confirmation | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L48`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendMembershipConfirmationMessage.php:L98` |
| Membership purchased | `SendSubscriptionPurchasedSeriesMessage` | Direct-debit payment series notice, behind a feature flag | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L71`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSubscriptionPurchasedSeriesMessage.php:L52-L82` |
| Product purchased | `SendStoreCollectionCodeMessage` | Store collection code | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L49`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendStoreCollectionCodeMessage.php:L42` |
| Password reset requested | `SendPasswordResetMessage` | Reset link, sent as system mail | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L50`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendPasswordResetMessage.php:L43-L85` |
| Last credit spent | `SendNoMoreCreditsMessage` | No credits remaining | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L51`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendNoMoreCreditsMessage.php:L58` |
| Signature requested | `SendSignatureRequestMessage` | Agreement signature request, with a separate message for a child | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L52`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php:L91-L136` |
| Agreement signed | `SendAgreementSignedConfirmation` | Signed-agreement confirmation | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L53`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendAgreementSignedConfirmation.php:L78` |
| Class booking created | `SendWaitingListConfirmation` | Waiting-list confirmation | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L61`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendWaitingListConfirmation.php:L51` |
| Course or time-slot booking created | `SendBookingConfirmation` | Booking confirmation, or its online-class variant | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L62-L63`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendBookingConfirmation.php:L52-L53` |
| Charge receipt requested | `SendReceiptMessage` | Receipt, only for the first charge of a group | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L69`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendReceiptMessage.php:L48-L69` |
| Mandate added | `MandateAddedConfirmation` | Mandate confirmation | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L70`, `api/app/Glofox/Domain/Transactional/Events/Listeners/MandateAddedConfirmation.php:L63-L79` |
| Location bank account created, updated or deleted | `SendExternalAccountCreatedMessage` | Fixed-wording notice to the location's active administrators, not to members. Two sibling listeners cover update and delete | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L72-L74`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendExternalAccountCreatedMessage.php:L45-L95` |
| Payment method invalidated | `SendPaymentMethodInvalidatedMessage` | Fixed-wording notice to the user | `api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L75`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendPaymentMethodInvalidatedMessage.php:L73-L94` |
| Wallet balance went negative | `SendInvoiceMessage` | Invoice; skipped when the message is disabled for the location | `api/app/Glofox/Domain/Wallets/Events/Providers/ListenerProvider.php:L16`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendInvoiceMessage.php:L74-L81` |
| Wallet credit refunded | `SendRefundMessage` | Refund notice | `api/app/Glofox/Domain/Wallets/Events/Providers/ListenerProvider.php:L17`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendRefundMessage.php:L31-L41` |
| User created | `SendWelcomeMessage` | Welcome | `api/app/Glofox/Domain/Users/Events/Providers/ListenerProvider.php:L18`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendWelcomeMessage.php:L56` |
| Online facility created | `ActivateOnlineBookingConfirmationEmailTemplate` | Sends nothing; switches on the online booking confirmation template | `api/app/Glofox/Domain/Facilities/Events/Providers/ListenerProvider.php:L14`, `api/app/Glofox/Domain/Transactional/Events/Listeners/ActivateOnlineBookingConfirmationEmailTemplate.php:L27` |
| None found | `SendPaymentFailedMessage` | Payment failed. The class exists; a search of `api/app` finds nothing that registers it | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendPaymentFailedMessage.php:L79` |

*Second pass of 18 December 2026.* Three rows of this table are traced end to end: the signature request and the signed confirmation in [33](33-forms-deep-dive.md), section B.1, with the document provider and the public link in the email, and the online-class variant of the booking confirmation in [32](32-video-deep-dive.md), section B.1, with the join link it carries.

Three more facts about this part of the monolith:

- **Language.** Before rendering, the dispatcher sets a translator to the location's language and country: `api/app/Glofox/Domain/Transactional/MessageDispatcher.php:L86-L108`, `api/app/Glofox/Domain/Translation/Translator.php:L28-L68`. The language is the location's, not the member's. See [20](20-communication-templates-deep-dive.md).
- **Other senders in the same folder.** Nine task classes send booking and sign-up notifications to members and staff. Two examples of where they are wired in: `api/app/Glofox/GlofoxServiceProvider.php:L1882-L1884`, `api/app/Controller/UsersController.php:L1054`. They were not traced.
- **Time-based triggers.** Five trigger classes cover messages such as "before membership expires" and "after not attending": `api/app/Glofox/Domain/Transactional/Triggers/Provider.php:L19-L28`. What runs them was not found by search, and they were not traced. See [17 §13](17-unknowns-and-gaps.md).

## D. Sequence diagrams

### D.1 Staff marketing email

```mermaid
sequenceDiagram
    autonumber
    participant D as Dashboard
    participant A as communications API
    participant B as BeeFree
    participant S as SNS commands topic
    participant Q as SQS send-email queue
    participant W as communications consumer
    participant C as Core API
    participant G as SendGrid
    participant M as MongoDB
    D->>A: POST /communications/v1/emails/send
    opt design JSON supplied
        A->>B: POST v1 message html
        B-->>A: HTML
    end
    A->>S: SendEmailV1 per user
    A-->>D: 200, even if a publish failed
    S->>Q: event SendEmailV1
    Q->>W: deliver
    W->>C: GET member, else GET staff
    W->>W: blocked domain? consent?
    W->>C: GET location
    W->>W: build headers, replace tokens
    W->>G: POST v3 mail send
    alt accepted
        W->>M: insert email_messages for persisted sources
        W->>C: POST interaction
        W-->>Q: acknowledge
    else rejected
        W->>M: insert FAILED for persisted sources
        W-->>Q: error, retried
    end
```

### D.2 Transactional email from the monolith

```mermaid
sequenceDiagram
    participant P as api Transactional Sender
    participant A as communications internal API
    participant S as SNS commands topic
    participant W as communications consumer
    participant G as SendGrid
    P->>P: data-leak validation
    opt one attachment
        P->>A: POST upload-attachment
        A-->>P: S3 URL
    end
    P->>S: SendEmailV1, is_marketing false
    alt publish succeeded
        S-->>W: via queue
        W->>G: POST v3 mail send
    else publish threw
        P->>G: SMTP send, fallback path
    end
```

### D.3 SendGrid event to insights

```mermaid
sequenceDiagram
    participant G as SendGrid
    participant H as communications webhook handler
    participant T as SNS webhooks topic
    participant R as communications-reports
    participant Y as MySQL email_report
    G->>H: POST event batch
    H->>H: keep origin CAMPAIGN and matching environment
    H->>H: verify ECDSA signature
    loop each kept event
        H->>T: CommunicationsWebhookEventV1
    end
    H-->>G: 200
    T-->>R: via communications-webhooks queue
    R->>R: decrypt PII fields
    R->>Y: insert unless event_id exists
```

## E. Implementation walkthrough

### Tokens

`communications` replaces these in subject and body: `BRANCH_EMAIL`, `BRANCH_NAME`, `MEMBER_FIRST_NAME`, `WEB_PORTAL_MEMBERSHIP_URL`, `FACEBOOK_URL`, `INSTAGRAM_URL`, `TWITTER_URL`, `WEBSITE_URL`, and `UNSUBSCRIBE_URL` for marketing mail only (`communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L392-L416`). `automations` resolves its own, larger set of merge tags before publishing. See [20](20-communication-templates-deep-dive.md).

### What gets stored

`email_messages` receives a row only when `context_data.sourceType` is one of four staff-facing values (dashboard or pro app, member profile or event details): `communications/cmd/communications/internal/model/email_message.go:L9-L41`. The row holds subject, full content, marketing flag, status and interaction ID. The SendGrid response body is logged but its message ID is not captured (`communications/cmd/communications/internal/sendgrid/client.go:L66-L76`), so a stored row cannot be joined to a SendGrid event by provider ID.

Attachments wait in an S3 bucket between upload and send, and the send step deletes them afterwards (step 12 in section C.2). The bucket definition also expires every object after seven days (`gf-app-infra/modules.tf:L2710-L2718`, `gf-app-infra/modules/s3/main.tf:L41-L51`), which clears uploads that were never sent or whose delete failed. One consequence follows from reading the two definitions together: a dead-letter queue keeps a command for 14 days (`gf-app-infra/modules/sqs/main.tf:L4-L14`), so a command replayed by hand after more than seven days would no longer find its attachment and would fail at the download in step 9.

### Error handling in the provider client

One attempt, no backoff. Any transport error or a status outside 200–300 becomes a generic error that propagates to the queue (`communications/cmd/communications/internal/sendgrid/client.go:L54-L76`). Retry is whatever the queue does, and the queue definitions are now known: a message is received at most twice, about two minutes apart, and then moves to a dead-letter queue (`gf-app-infra/modules/sqs/main.tf:L4-L28`, `communications/cmd/communications/internal/queue/consumer.go:L14-L15`). See [24](24-messaging-infrastructure-and-alerting.md), section D.1.

### Recommended reading order

| Step | File | Function | Purpose | Next |
|---|---|---|---|---|
| 1 | `communications/cmd/communications/internal/usecases/sendmail/apihandler.go:L54-L74` | `SendEmail` | HTTP entry | 2 |
| 2 | `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L54-L89` | `Process` | BeeFree and fan-out | 3 |
| 3 | `communications/cmd/communications/internal/queue/emailconsumer.go:L97-L119` | `dispatchSendEmailEvent` | Event routing | 4 |
| 4 | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L76-L134` | `Handle` | Orchestration | 5 |
| 5 | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L155-L221` | `createMailRequest` | Consent, sender, tokens | 6 |
| 6 | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210` | `getSubUserApiKey` | Tenant account selection | 7 |
| 7 | `communications/cmd/communications/internal/sendgrid/client.go:L38-L79` | `SendMail` | Provider call | 8 |
| 8 | `communications/cmd/communications/internal/usecases/webhook/payload.go:L49-L91` | `Run` | Event verification | 9 |
| 9 | `communications/cmd/communications-reports/internal/usecases/webhook/handler.go:L60-L87` | `processEvent` | Event storage | 10 |
| 10 | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L135-L165` | `Unsubscribe` | Opt-out | end |

## Limitations visible in code

| Limitation | Evidence |
|---|---|
| API returns success when publishing fails | `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L79-L88` |
| No deduplication in `communications`; a retry after a SendGrid success but before acknowledgement resends. Sends requested by `automations` have a guard upstream, see [23](23-automations-send-decisions.md) | `communications/cmd/communications/internal/usecases/sendmail/handler.go:L106-L134` |
| Message history limited to four source types | `communications/cmd/communications/internal/model/email_message.go:L9-L14` |
| Delivery events only for campaign origin | `communications/cmd/communications/internal/usecases/webhook/service.go:L106-L115` |
| Custom sender domains require a code change | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L249-L272` |
| No bounce or complaint suppression logic | Not found in the analysed repositories |
| No throttling or rate limiting in `communications`. No scheduling in `communications`; `automations` schedules campaign messages and delayed triggers, and the Core API has five time-based transactional triggers that were not traced | Not found by a search of the first five repositories. See [23](23-automations-send-decisions.md) and section C.7. Outside `communications`, two request limits were found on 18 December (password reset in `users`, second factor in the login service) and the public gateway has a default throttle: [27](27-users-auth-and-audience-services.md), [25](25-gateway-routing-and-exposure.md) |
| No general inbound mailbox | Not found. The only inbound path is mail-to unsubscribe |
| Priority queue carries only sign-in and verification codes | Found on 18 December 2026: `auth-v2` is the only publisher of the priority attribute in the analysed repositories (`auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48`). Password-reset, welcome and booking mail share the standard queue with campaigns. The queue is created in production and development but not in staging (`gf-app-infra/configs/platform.tfvars:L142`) |
| Two receives, then the dead-letter queue. No alarm on the email-to-address and new-member queues or their dead-letter queues | `gf-app-infra/modules/sqs/main.tf:L4-L28`; keyword search of the alarm repository, see [24](24-messaging-infrastructure-and-alerting.md), section H |
| `auth-v2` emails are outside the template system: English only, not editable per location | `auth-v2/cmd/auth-v2/usecase/mfa/mfa.go:L79-L95` |

## IPS Part C answers for email

| Question | Answer from code |
|---|---|
| Provider and account structure | SendGrid. Sub-users: test, system, shared customer, plus three corporate-specific sub-users. Six API keys and four webhook verification keys in configuration. |
| Custom domain setup, manual or automated | Manual and in code. Each custom domain is a set of Go constants, an API key and a webhook key. |
| Marketing and transactional separation | By flag, not by account. `is_marketing` controls consent, unsubscribe headers and the unsubscribe token. |
| Bounce, spam and unsubscribe handling | Bounce and spam events stored for campaign mail only. Unsubscribe by link, RFC 8058 one-click and mail-to; see [08](08-communication-preferences.md). |
| Inbound inbox | Not found. |
