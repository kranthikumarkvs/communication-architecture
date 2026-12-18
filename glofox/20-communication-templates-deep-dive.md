# 20 — Communication templates deep dive

An additional capability, documented because the IPS template lists "communication templates" as one of its six features. Confidence: CONFIRMED unless a row says otherwise.

**Update of 18 December 2026.** Four facts were added from the repositories read since the first version. WhatsApp templates and their approval are now described from the GymSales code. The emails that `auth-v2` sends are built outside every mechanism below. The one template-by-identifier send that was found is the password-reset email from `users`. And the production route table sends the transactional template routes to the Core API implementation. The six sources in the table are unchanged.

## A. Functional overview

There is no single template system. Message content comes from **six separate places**, each with its own storage, variables and editor.

| # | Template source | Channel | Authored by | Stored in | Evidence |
|---|---|---|---|---|---|
| 1 | Transactional email templates: platform defaults with per-location overrides | Email | Platform (defaults); location staff (overrides, enable or disable, copy recipients) | Core DB `transactional_messages_defaults`, `transactional_messages` | `communications/cmd/communications/internal/model/transactional_message.go:L18-L53` |
| 2 | Automation email templates: visual designs | Email | Location staff; enterprise templates for corporate groups | `automations` DB `email_templates` | `automations/workflows/src/main/java/com/glofox/automations/email_templates/domain/entities/EmailTemplate.java:L14-L26` |
| 3 | Inline content on a workflow or campaign action | SMS, push | Location staff in the automation editor | Inside the workflow documents in the `automations` DB | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/sms/SMSActionExecutor.java:L160-L167` |
| 4 | Ad-hoc staff message | Email (visual editor or HTML), SMS, WhatsApp free text, push | Location staff at send time | Not stored as a template. Email content is stored with the sent message for four source types | `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L54-L89` |
| 5 | WhatsApp templates | WhatsApp | GymSales users, per company. An administrator marks a template approved and enters the provider's content identifier (18 Dec) | GymSales | `communications/cmd/communications/internal/usecases/gymsales_templates/apihandler.go:L49-L52`, `gymsales/app/controllers/api/v1/templates_controller.rb:L25-L93`, `gymsales/app/controllers/admin/templates_controller.rb:L29` |
| 6 | Legacy SMS templates | SMS | Not traced | Core DB `message_templates` | `horus/app/src/messages/entities/MessageTemplate.ts:L4-L24` |

Eight further kinds of fixed wording behave like templates. Rows four and five were found on 18 December 2026, and the last three in the second pass that day:

| Wording | Stored in | Evidence |
|---|---|---|
| Consent text shown to members and to staff, per channel and purpose | `consent_schemas` documents | `communications/cmd/communications/internal/model/consent_schema.go:L44-L61` |
| SMS opt-out and standard-rates suffix | Core API dictionary per location | `communications/cmd/communications/internal/repo/send_sms/repo.go:L71-L89` |
| Unsubscribe confirmation and result pages | Compiled into `communications` | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L89-L102` |
| Sign-in code, account verification code and "password has changed" emails | Three HTML files inside `auth-v2`, with subjects fixed in code. English only; a location cannot edit them | `auth-v2/cmd/auth-v2/usecase/mfa/mfa.go:L79-L95`, `auth-v2/cmd/auth-v2/usecase/notifications/send_change_password_notification.go:L69-L82` |
| WhatsApp first-contact consent notice | A text constant in GymSales, sent as a template before the first message to a recipient | `gymsales/app/models/template.rb:L29`, `gymsales/app/models/external_whatsapp.rb:L135-L172` |
| Cancellation-request emails for a membership and for an add-on | Two files inside `automations`. English only; a location cannot edit them ([33](33-forms-deep-dive.md), section B.6) | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/InstantActionTemplateLoader.java:L16-L20`, `automations/executors/src/main/resources/templates/membership_cancellation_request_email.json:L2-L10` |
| Waiver and terms texts, among them the SMS consent waiver shown when a member agrees to SMS marketing | Per location in the Core API. The waiver and the membership-purchase text are also written to the agreements service ([33](33-forms-deep-dive.md), section B.2) | `api/app/Model/TermsCondition.php:L79-L92`, `api/app/Controller/TermsConditionsController.php:L149-L231` |
| Agreement documents that a member signs | Documents and versions in the agreements service; the signing page is at the document provider ([33](33-forms-deep-dive.md), section B.1) | `gopkg/cmd/electronic-agreements/usecases/agreement.go:L104-L127` |

## B. Technical architecture

```mermaid
flowchart TB
    subgraph authoring["Authoring"]
        ST["Location staff"]
        BEE["BeeFree visual editor"]
        GSA["GymSales template management<br/>manual approval flag"]
    end
    subgraph storage["Where content lives"]
        TD[("Core DB<br/>transactional_messages_defaults")]
        TM[("Core DB<br/>transactional_messages")]
        ET[("automations DB<br/>email_templates")]
        WF[("automations DB<br/>workflow and campaign actions")]
        GST[("GymSales templates")]
        MT[("Core DB<br/>message_templates, legacy")]
    end
    subgraph render["Who renders"]
        CM["communications<br/>messages use case"]
        CT["communications<br/>mail manager tokens"]
        AE["automations executors"]
        CW["communications<br/>WhatsApp service"]
        HO["horus<br/>automated message builder"]
    end
    ST --> TM
    ST --> BEE --> ET
    ST --> WF
    GSA --> GST
    TD --> CM
    TM --> CM
    ET --> AE
    WF --> AE
    AE -- "rendered HTML or text<br/>in the command" --> CT
    CM --> CT
    GST --> CW
    MT --> HO
```

Rendering is split. `automations` resolves its own merge tags and sends finished content inside the command. `communications` then applies a second, smaller token pass to email. WhatsApp templates are filled by `communications` at send time. No shared rendering component exists.

## C. End-to-end workflow

### C.1 Transactional email templates

| # | Step | Evidence |
|---|---|---|
| 1 | Staff list templates, preview one, and save an override through `/2.0/messages/templates`, `/2.0/messages/preview`, `/2.0/messages/upsert`. These paths exist in the Core API and again in `communications` | `api/app/Config/routes/2.0/messages.php:L4-L31`, `communications/cmd/communications/internal/usecases/messages/apihandler.go:L29-L51` |
| 2 | At send time the location's override is merged over the platform default, looked up by `identifier` | `communications/cmd/communications/internal/repo/transactionalmessages/repo.go:L67-L86` |
| 3 | A disabled template stops the send | `communications/cmd/communications/internal/usecases/sendmail/from_template.go:L64-L71` |
| 4 | Every variable the template declares must be present, or rendering fails | `communications/cmd/communications/internal/usecases/messages/render.go:L13-L52` |
| 5 | Subject and content are composed and wrapped in an HTML layout with the location's branding | `communications/cmd/communications/internal/usecases/messages/render.go:L28-L34` |
| 6 | Copy recipients from the template become CC and BCC | `communications/cmd/communications/internal/usecases/sendmail/from_template.go:L78-L86` |

Two facts added on 18 December 2026. The production route table sends `/messages`, `/messages/{proxy+}` and `/2.0/messages/{proxy+}` to the Core API, so step 1 is served by the Core API implementation in production and the copy in `communications` is not yet the one staff reach (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L253-L260`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L739-L742`). Steps 2 to 6 run in `communications` whenever a command asks for a template by identifier, and the only publisher of such a command found is the password-reset flow in `users`, with the identifier `RESET_PASSWORD` and three variables (`users/cmd/users/internal/notifications/internal/wire/wire.go:L12-L21`, `users/cmd/users/internal/notifications/internal/mapper/password_reset.go:L17-L31`).

**Templates that staff see only when a feature is on (second pass of 18 December 2026).** The online class booking confirmation is left out of the list unless the location has the live feature, and the signature request and the signed confirmation unless electronic agreements are on for the location. The same two filters exist in the Core API and in `communications`: `api/app/Glofox/Domain/Transactional/Filters/OnlineBookingConfirmationTemplateFilter.php:L26-L39`, `communications/cmd/communications/internal/usecases/messages/service.go:L87-L90`, `communications/cmd/communications/internal/usecases/messages/list_mapper.go:L139-L167`. The 23 identifiers that `communications` accepts are listed in `communications/cmd/communications/internal/usecases/messages/identifiers.go:L4-L26`. What these templates carry is in [32](32-video-deep-dive.md), section B.1, and [33](33-forms-deep-dive.md), section B.1.

A template record carries: subject, content, enabled flag, identifier, triggers, copy recipients, layout name and declared variables. Defaults add type, description, name, a "configurable" flag and an "excluded" flag (`communications/cmd/communications/internal/model/transactional_message.go:L18-L49`).

The Core API also renders transactional email itself and publishes the finished HTML (`api/app/Glofox/Domain/Transactional/Sender.php:L41-L110`). The emails it starts are listed in [04](04-email-deep-dive.md), section C.7.

### C.2 Automation email templates

| # | Step | Evidence |
|---|---|---|
| 1 | Staff design an email in the BeeFree editor embedded in the dashboard. The dashboard gets an editor token from `communications` | `communications/cmd/communications/internal/usecases/beefree/apihandler.go:L25` |
| 2 | The design is saved as a template: name, content, thumbnail, location, namespace, corporate ID, enterprise flag, soft-delete timestamp | `automations/workflows/src/main/java/com/glofox/automations/email_templates/domain/entities/EmailTemplate.java:L14-L26` |
| 3 | API: list, get, create, delete. No update route in this controller | `automations/interfaces/web/src/main/java/com/glofox/automations/interfaces/web/controllers/EmailTemplateController.java:L29-L149` |
| 4 | When a workflow or campaign action runs, the executor replaces merge tags, adds the unsubscribe URL for marketing mail and publishes `SendEmailV1` with the HTML | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BeeFreeEmailActionExecutor.java:L64-L94` |

Enterprise templates (shared from a corporate group to its locations) are indicated by the `isEnterprise` flag and by bulk-update commands for email templates in the shared contract (`communications/vendor/github.com/glofoxinc/message-libs-go/consumer/bulk_updates_commands_email_templates.go:L19-L54`). The distribution flow was not traced.

### C.3 SMS and push content in automations

Text is typed into the action. Merge tags are replaced by the executor before the command is published (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/sms/SMSActionExecutor.java:L160-L167`). `communications` then appends the opt-out or standard-rates suffix to SMS. No template entity exists for SMS or push.

### C.4 WhatsApp

Staff or an automation choose a template ID from the list `communications` proxies from GymSales. At send time `communications` fetches the template body, checks that every token is one of three allowed names and sends ordered variable values (see [06](06-whatsapp-deep-dive.md)).

On the GymSales side, read on 18 December 2026 ([28](28-gymsales-side-of-whatsapp.md), section E):

| Fact | Evidence |
|---|---|
| Templates are GymSales records per company and channel. The partner API returns 50 at a time, at most 100 | `gymsales/app/controllers/api/v1/templates_controller.rb:L19-L20`, `gymsales/app/controllers/api/v1/templates_controller.rb:L50-L56` |
| The approval status Glofox sees is derived from one boolean: approved or pending | `gymsales/app/controllers/api/v1/templates_controller.rb:L126-L135` |
| That boolean and the provider's content identifier are form fields set by an administrator. No code reads the approval status from the provider | `gymsales/app/controllers/templates_controller.rb:L149`, `gymsales/app/controllers/admin/templates_controller.rb:L29` |
| Three GymSales placeholders are translated to the Glofox token names before a template is returned | `gymsales/app/controllers/api/v1/templates_controller.rb:L13-L17`, `gymsales/app/controllers/api/v1/templates_controller.rb:L137-L141` |
| At send time the template goes to the provider as a content identifier with variables. A template without the identifier fails then | `gymsales/app/workers/external_whatsapp_sender_worker.rb:L75-L96` |

## D. Sequence diagram

```mermaid
sequenceDiagram
    participant S as Staff in dashboard
    participant C as communications API
    participant B as BeeFree
    participant A as automations API
    participant X as automations executor
    participant T as SNS commands topic
    participant W as communications consumer
    S->>C: POST beefree auth
    C->>B: login
    B-->>S: editor session
    S->>A: POST v3 automations email-templates
    Note over A: template stored with location and namespace
    S->>A: attach template to a workflow action
    X->>X: action due, load template
    X->>X: replace merge tags, add unsubscribe URL
    X->>T: SendEmailV1 with rendered HTML
    T-->>W: via send-email queue
    W->>W: second token pass, headers, consent
    W->>W: send through SendGrid
```

## E. Implementation walkthrough

### Variables

Two token lists exist and they are not the same.

| Renderer | Tokens | Evidence |
|---|---|---|
| `automations` | 43 merge tags: member name, email and phone; branch name and email; event name, date and time; visit count; unsubscribe URL; web-portal and social URLs; request date and time; cancellation reason; membership and add-on details; invoice items, amount, date and payment link; previous branch name | `automations/common/src/main/java/com/glofox/automations/common/tokenizer/Tokens.java:L3-L47` |
| `communications` tokenizer package | 22 tokens: member first and last name; branch name, email, logo and colour; content; event date, time and name; unsubscribe display, URL and text; visit count; contact and reply-to display flags; web-portal, website and social URLs | `communications/cmd/gk/tokenizer/tokens.go:L3-L26` |
| `communications` email send path | 9 of those | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L392-L416` |
| `communications` WhatsApp | 3: member first name, branch name, branch email | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L756-L763` |

Tokens are written in square brackets and matched case-insensitively. A token that `communications` does not know is left in the text as written (`communications/cmd/gk/tokenizer/tokenizer.go:L69-L95`). For WhatsApp an unknown token is an error.

### Localisation

No template model in `communications` or `automations` has a language or locale field. The SMS suffix lookup passes a fixed language (`communications/cmd/communications/internal/repo/send_sms/repo.go:L84`). Translated variants of a template: not found.

The Core API is the exception. When it renders a transactional email it sets a translator to the location's language and country, and several of its fixed templates take their wording from it: `api/app/Glofox/Domain/Transactional/MessageDispatcher.php:L86-L108`, `api/app/Glofox/Domain/Translation/Translator.php:L28-L68`. The language is the location's, not the member's. *Corrected on 17 December 2026: the first version said there was no localisation.*

### Approval and versioning

| Topic | Finding |
|---|---|
| Approval workflow before a template can be used | NOT FOUND for email, SMS and push. WhatsApp approval is recorded in GymSales as a manual flag; nothing checks it against the provider (18 Dec) |
| Version history of a template | NOT FOUND. Automation templates have create and delete only; transactional overrides are upserted in place |
| Content checks | Optional moderation call behind a feature flag (`api/app/Glofox/Domain/Communications/Services/CommunicationsClient.php:L91-L126`); a data-leak validator in the Core API before publishing email (`api/app/Glofox/Domain/Communications/Services/CommunicationsPublisher.php:L43-L55`) |
| Preview | Transactional: preview route. Staff email: preview sends a real email with a subject prefix (`communications/cmd/communications/internal/usecases/sendmail/processing/builder.go:L41-L52`) |

### Recommended reading order

| Step | File | Function | Purpose | Next |
|---|---|---|---|---|
| 1 | `communications/cmd/communications/internal/model/transactional_message.go:L18-L53` | models | Transactional template shape | 2 |
| 2 | `communications/cmd/communications/internal/usecases/messages/apihandler.go:L29-L51` | routes | Template API | 3 |
| 3 | `communications/cmd/communications/internal/usecases/messages/render.go:L13-L52` | `RenderTransactionalEmail` | Rendering | 4 |
| 4 | `communications/cmd/communications/internal/usecases/sendmail/from_template.go:L50-L106` | `HandleSendEmailFromTemplate` | Template-triggered send | 5 |
| 5 | `automations/workflows/src/main/java/com/glofox/automations/email_templates/domain/entities/EmailTemplate.java:L14-L26` | entity | Automation template shape | 6 |
| 6 | `automations/common/src/main/java/com/glofox/automations/common/tokenizer/Tokens.java:L3-L47` | enum | Merge tags | 7 |
| 7 | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BeeFreeEmailActionExecutor.java:L64-L94` | executor | Rendering and publish | 8 |
| 8 | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L392-L416` | `buildTokenizer` | Second token pass | end |

## Limitations visible in code

| Limitation | Evidence |
|---|---|
| Six content sources, no shared model | Section A |
| Two renderers with different token sets for email | Section E |
| Templates are per channel; nothing links an email template to an SMS or push version of the same message | NOT FOUND |
| Localisation only in the Core API renderer, by the location's language | `api/app/Glofox/Domain/Translation/Translator.php:L28-L68` |
| No versioning or approval | NOT FOUND |
| The same template routes are implemented in two services. Production traffic goes to the Core API one (18 Dec) | `api/app/Config/routes/2.0/messages.php:L4-L31`, `communications/cmd/communications/internal/usecases/messages/apihandler.go:L29-L51`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L739-L742` |
| Emails from `auth-v2` are outside every template mechanism: English only, not editable per location (18 Dec) | `auth-v2/cmd/auth-v2/usecase/mfa/mfa.go:L79-L95` |
| WhatsApp approval is a manual flag in another product; a template can be marked approved there and still be rejected by the provider at send time (18 Dec) | `gymsales/app/controllers/admin/templates_controller.rb:L29`, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L143-L167` |
| WhatsApp templates accept three variables | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L756-L763` |
| The two cancellation-request emails are fixed files: English only, not editable per location (18 Dec, second pass) | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/InstantActionTemplateLoader.java:L41-L52` |
| The wording a member accepts for SMS marketing is a free text per location, may be empty, and is not linked to the consent record (18 Dec, second pass) | `api/app/Model/TermsCondition.php:L79-L92`, `api/app/Glofox/Response/Transformers/WaiversTransformer.php:L43-L45` |

## IPS Part C answers for communication templates

| Question | Answer from code |
|---|---|
| Who authors them | Staff at each location for automation templates, inline SMS and push text, and transactional overrides. Platform defaults for transactional email. GymSales users for WhatsApp. Engineers for the `auth-v2` emails, which are files in that service. Whether end customers of the gym author anything: no. |
| Variables and localisation | Square-bracket tokens; 43 in `automations`, fewer in `communications`, three for WhatsApp. Localisation only in the Core API renderer, by the location's language. The `auth-v2` emails are English only. |
| Approval and versioning | Not found for email, SMS and push. WhatsApp: a manual approval flag in GymSales, not checked against the provider. No versioning anywhere. |
| Per channel or shared | Per channel. |
| Where stored | Core DB (transactional, legacy SMS), `automations` DB (email designs, inline content), GymSales (WhatsApp), consent schemas and dictionary for fixed wording, and files in `auth-v2` for its three emails. |
| Link to automations and workflows | Automation actions reference an email template or carry inline text; WhatsApp actions carry a GymSales template ID. Transactional templates are triggered by identifier from other services. |
