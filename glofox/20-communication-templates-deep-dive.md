# 20 — Communication templates deep dive

An additional capability, documented because the IPS template lists "communication templates" as one of its six features. Confidence: CONFIRMED unless a row says otherwise.

## A. Functional overview

There is no single template system. Message content comes from **six separate places**, each with its own storage, variables and editor.

| # | Template source | Channel | Authored by | Stored in | Evidence |
|---|---|---|---|---|---|
| 1 | Transactional email templates: platform defaults with per-location overrides | Email | Platform (defaults); location staff (overrides, enable or disable, copy recipients) | Core DB `transactional_messages_defaults`, `transactional_messages` | `communications/cmd/communications/internal/model/transactional_message.go:L18-L53` |
| 2 | Automation email templates: visual designs | Email | Location staff; enterprise templates for corporate groups | `automations` DB `email_templates` | `automations/workflows/src/main/java/com/glofox/automations/email_templates/domain/entities/EmailTemplate.java:L14-L26` |
| 3 | Inline content on a workflow or campaign action | SMS, push | Location staff in the automation editor | Inside the workflow documents in the `automations` DB | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/sms/SMSActionExecutor.java:L160-L167` |
| 4 | Ad-hoc staff message | Email (visual editor or HTML), SMS, WhatsApp free text, push | Location staff at send time | Not stored as a template. Email content is stored with the sent message for four source types | `communications/cmd/communications/internal/usecases/sendmail/processing/service.go:L54-L89` |
| 5 | WhatsApp templates | WhatsApp | Not visible; owned by GymSales | GymSales | `communications/cmd/communications/internal/usecases/gymsales_templates/apihandler.go:L49-L52` |
| 6 | Legacy SMS templates | SMS | Not traced | Core DB `message_templates` | `horus/app/src/messages/entities/MessageTemplate.ts:L4-L24` |

Three further kinds of fixed wording behave like templates:

| Wording | Stored in | Evidence |
|---|---|---|
| Consent text shown to members and to staff, per channel and purpose | `consent_schemas` documents | `communications/cmd/communications/internal/model/consent_schema.go:L44-L61` |
| SMS opt-out and standard-rates suffix | Core API dictionary per location | `communications/cmd/communications/internal/repo/send_sms/repo.go:L71-L89` |
| Unsubscribe confirmation and result pages | Compiled into `communications` | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L89-L102` |

## B. Technical architecture

```mermaid
flowchart TB
    subgraph authoring["Authoring"]
        ST["Location staff"]
        BEE["BeeFree visual editor"]
        GSA["GymSales template management<br/>not visible"]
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

A template record carries: subject, content, enabled flag, identifier, triggers, copy recipients, layout name and declared variables. Defaults add type, description, name, a "configurable" flag and an "excluded" flag (`communications/cmd/communications/internal/model/transactional_message.go:L18-L49`).

The Core API also renders transactional email itself and publishes the finished HTML (`api/app/Glofox/Domain/Transactional/Sender.php:L41-L110`). Which emails use which renderer was not mapped one by one.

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

No template model has a language or locale field. The SMS suffix lookup passes a fixed language (`communications/cmd/communications/internal/repo/send_sms/repo.go:L84`). Translated variants of a template: Not found in the analysed repositories.

### Approval and versioning

| Topic | Finding |
|---|---|
| Approval workflow before a template can be used | NOT FOUND for email, SMS and push. WhatsApp approval happens outside Glofox |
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
| No localisation | NOT FOUND |
| No versioning or approval | NOT FOUND |
| The same template routes are implemented in two services | `api/app/Config/routes/2.0/messages.php:L4-L31`, `communications/cmd/communications/internal/usecases/messages/apihandler.go:L29-L51` |
| WhatsApp templates accept three variables | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L756-L763` |

## IPS Part C answers for communication templates

| Question | Answer from code |
|---|---|
| Who authors them | Staff at each location for automation templates, inline SMS and push text, and transactional overrides. Platform defaults for transactional email. GymSales for WhatsApp. Whether end customers of the gym author anything: no. |
| Variables and localisation | Square-bracket tokens; 43 in `automations`, fewer in `communications`, three for WhatsApp. No localisation found. |
| Approval and versioning | Not found, except WhatsApp approval outside Glofox. |
| Per channel or shared | Per channel. |
| Where stored | Core DB (transactional, legacy SMS), `automations` DB (email designs, inline content), GymSales (WhatsApp), consent schemas and dictionary for fixed wording. |
| Link to automations and workflows | Automation actions reference an email template or carry inline text; WhatsApp actions carry a GymSales template ID. Transactional templates are triggered by identifier from other services. |
