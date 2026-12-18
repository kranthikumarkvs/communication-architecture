# 13 — Forms deep dive

Confidence for this document: CONFIRMED for what the code and definitions contain at the pinned commits, unless a row says otherwise. Each "not found" rests on a keyword search of the thirteen Glofox repositories with vendored code left out; the searches are listed in section H. `gymsales` belongs to another product and was not searched for this document.

## A. Functional overview

**What the code contains.** Electronic agreements signed through a document provider, waivers and terms, registration fields with a location's own questions, lead source capture, a bot check, cancellation-request emails.

**What was not found.** A form builder, surveys, lead-capture pages. Section H lists what was searched for.

**Related documents.** The agreement emails are among the transactional messages in [04](04-email-deep-dive.md), section C.7; the consent given on a form is in [07](07-consent-management-deep-dive.md) and [18](18-users-auth-and-audience-services.md); the queues and alarms of the agreements path are in [23](23-messaging-infrastructure-and-alerting.md). The neighbouring areas have deep dives of their own: [09](09-in-app-deep-dive.md) for in-app communication, [10](10-chat-deep-dive.md) for chat, [11](11-voice-deep-dive.md) for voice and [12](12-video-deep-dive.md) for video.

## B. Architecture and workflow

### B.1 Electronic agreements

A member signs a document, such as a liability waiver at sign-up or a contract when buying a membership, through a document provider. Glofox sends the emails itself.

| Component | Role | Evidence |
|---|---|---|
| Agreements service (`gopkg/cmd/electronic-agreements`) | Holds documents, versions and agreements; talks to the provider. Its own description: a function that creates legally binding agreements between members and studios through a third-party document provider | `gopkg/cmd/electronic-agreements/usecases/agreement.go:L104-L127` |
| Document provider | PandaDoc | `gopkg/cmd/electronic-agreements/drivers/document/pandadoc/document.go:L287-L296` |
| Core API | Routes for staff and apps, the emails, and the receiver for status changes | `api/app/Config/routes/2.2/electronic_agreements.php:L7-L135`, `api/app/Config/routes/2.3/electronic_agreements.php:L6-L10` |
| Queue and topics | One queue for the service, one for provider webhooks, two topics, and a subscription that posts status changes to the Core API | `gf-app-infra/modules.tf:L959-L1020` |
| Production routes | `/agreements/` and below, and `/v3.0/document-templates` and below, go to a backend named `agreements` | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L295-L300`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1433-L1438` |

A document has a kind, signature or confirmation (`api/app/Glofox/Domain/ElectronicAgreements/Kind.php:L9-L10`), and a trigger: the member has signed in, or a membership was bought (`api/app/Glofox/Domain/ElectronicAgreements/Trigger.php:L10-L11`). The platform on which it was accepted is recorded: dashboard, staff app, member app, web portal, kiosk, other or imported (`api/app/Glofox/Domain/ElectronicAgreements/Platform.php:L9-L15`).

**How an agreement starts.**

| Start | What happens | Evidence |
|---|---|---|
| A member is added | The agreements service creates the waiver agreement for the location's "member signed in" document. Imports, transfers, re-registrations and users who are not members are skipped | `gopkg/cmd/electronic-agreements/usecases/events/glofox/event_handler.go:L260-L296`, `gopkg/cmd/electronic-agreements/usecases/events/glofox/event_handler.go:L534-L548` |
| A membership is bought | The service creates the membership agreement. A second agreement for the same membership is not created | `gopkg/cmd/electronic-agreements/usecases/events/glofox/event_handler.go:L210-L258` |
| Staff or an app create or send one | The Core API creates the agreement, or sends an existing one, and raises "signature was requested" | `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L258-L319`, `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L188-L227` |

**The emails.** Three transactional templates, each of which a location can switch off.

| Template | Sent when | To | Evidence |
|---|---|---|---|
| `EA_SIGNATURE_REQUEST` | A signature is requested | The member | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php:L90-L119` |
| `EA_CHILD_SIGNATURE_REQUEST` | A signature is requested for a child, and a flag for parental signature is on for the location | The parent, with the child's first name in the text | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php:L76-L82`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php:L122-L172` |
| `EA_AGREEMENT_SIGNED_CONFIRMATION` | An agreement moves from outstanding to accepted | The member | `api/app/Glofox/Domain/ElectronicAgreements/Events/AgreementStateChangedEventHandler.php:L26-L49`, `api/app/Glofox/Domain/Transactional/Events/Listeners/SendAgreementSignedConfirmation.php:L75-L107` |

The listeners are registered beside the other transactional ones (`api/app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php:L52-L53`), and the three identifiers are in the template list of `communications` (`communications/cmd/communications/internal/usecases/messages/identifiers.go:L21-L23`). The first and third are hidden from staff, and the document variables removed from other templates, unless the agreements feature is on for the location (`communications/cmd/communications/internal/usecases/messages/service.go:L89-L90`, `communications/cmd/communications/internal/usecases/messages/list_mapper.go:L153-L179`).

**The provider does not email the member.** When the service sends a document at the provider it sets a "silent" flag to the opposite of a setting named for sending emails (`gopkg/cmd/electronic-agreements/drivers/document/pandadoc/document.go:L287-L292`). That setting is false in the configuration file of every stage, production included (`gopkg/infra/configs/plat.json:L34`, mapped at `gopkg/cmd/electronic-agreements/serverless.yml:L82`; all thirteen stage files were checked). So the only emails a member receives about an agreement are the three above, sent by Glofox through SendGrid.

**End to end.** The sequence is drawn in section D.1. Its steps, with their evidence:

| # | Step | Evidence |
|---|---|---|
| 1 | The link in the signature email is the Core API redirect route with the member, location, document and an optional membership reference in the query string | `api/app/Glofox/Domain/ElectronicAgreements/Services/AgreementRedirectUrlGenerator.php:L23-L44` |
| 2 | The redirect route sends the browser to an agreement viewer or to the provider's page for that member's agreement | `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L365-L409` |
| 3 | The provider calls a webhook listener in `gopkg`. The listener accepts a call for any integration name and publishes it as an event named after that integration, without checking it | `gopkg/cmd/webhooks/usecases/listener.go:L44-L46`, `gopkg/cmd/webhooks/usecases/listener.go:L62-L97` |
| 4 | The agreements service takes the event from its queue and checks the provider's signature before it acts | `gf-app-infra/modules.tf:L959-L975`, `gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L96-L126` |
| 5 | The service publishes "agreement state changed" with the member, location, agreement, old and new status | `gopkg/cmd/electronic-agreements/interfaces/notifications.go:L39-L66` |
| 6 | A subscription posts that event to the Core API, which checks the topic's message signature, then raises "agreement was signed" when the status moved from outstanding to accepted | `gf-app-infra/modules.tf:L1012-L1020`, `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L326-L355`, `api/app/Glofox/Domain/ElectronicAgreements/Events/AgreementStateChangedEventHandler.php:L26-L49` |

**Failures and alarms.** The service queue allows two receives before the dead-letter queue (`gf-app-infra/modules.tf:L972`). Unlike most of what this package covers, this path is alarmed: latency and errors of the function, age and depth of both queues, and any message in either dead-letter queue (`gf-cloudwatch-alarms/modules.tf:L2098-L2122`, `gf-cloudwatch-alarms/modules.tf:L2127-L2157`, `gf-cloudwatch-alarms/modules.tf:L2159-L2211`).

Owner of the Core API side: `@glofoxinc/agreements` (`api/CODEOWNERS:L84`). `gopkg` has no `CODEOWNERS` file, so no owner is named for the service from that repository.

### B.2 Waivers and terms

Before electronic agreements, and still beside them, a location keeps "terms and conditions" texts that a member accepts with a tick.

| Type | Shown when | Evidence |
|---|---|---|
| Waiver | The member signs up | `api/app/Model/TermsCondition.php:L79-L92` |
| Membership purchase | The member buys a membership | Same |
| First pay-as-you-go payment | A pay-as-you-go member books a first class | Same |
| SMS consent waiver | The member gives consent to SMS marketing | Same, and `api/app/Model/TermsCondition.php:L105-L118` |
| Parental waiver | Present in the newer list of types only | `api/app/Glofox/Domain/Terms/Type.php:L14-L18` |

The older model accepts four types (`api/app/Model/TermsCondition.php:L62-L65`). Acceptance is stored on the member as three true-or-false fields, one for each of the first three types (`api/app/Model/User.php:L365-L373`). Reading goes through `/2.0/waivers`, which accepts only GET (`api/app/Config/routes/2.0/waivers.php:L3-L15`, `api/app/Controller/TermsConditionsController.php:L94-L105`).

When staff save a waiver or a membership-purchase text, the Core API writes it to the agreements service as a new document version and then to its own collection. The other types are stored in the Core API only (`api/app/Controller/TermsConditionsController.php:L149-L231`, `api/app/Glofox/Infrastructure/ElectronicAgreements/ElectronicAgreementsHttpClient.php:L408-L411`, `api/app/Glofox/Domain/ElectronicAgreements/Trigger.php:L17-L27`).

**Why this matters for consent.** The SMS consent waiver is the wording a member sees when agreeing to SMS marketing. It is a per-location text, it can be empty (`api/app/Glofox/Response/Transformers/WaiversTransformer.php:L43-L45`), and no code was found that ties a consent record to the version of the text that was shown. [07](07-consent-management-deep-dive.md) describes what a consent record holds.

Owner: `@glofoxinc/agreements` (`api/CODEOWNERS:L15`, `api/CODEOWNERS:L46`, `api/CODEOWNERS:L129`, `api/CODEOWNERS:L230`).

### B.3 Registration: the fields, and a location's own questions

Registration is a public route in the Core API (`api/app/Glofox/Http/Requests/Middlewares/AllowPublicRoutes.php:L37-L56`). The form itself is in a front end that was not analysed; what follows is what the server accepts.

| What the server accepts | Evidence |
|---|---|
| Name, phone, email, password, date of birth, gender, emergency contact, lead status, the waiver tick, and answers | `api/app/Controller/UsersController.php:L532-L547` |
| Address, the marketing flag, origin, a partner identifier and a parent for a child account, after the consent fields are filtered | `api/app/Controller/UsersController.php:L561-L596` |
| The same shape in the newer `users` service, with a guardian waiver tick, a consent object, lead source data and a picture | `users/cmd/users/internal/aggregation/internal/api/request.go:L12-L39` |

**A location's own questions.** A location holds a list of questions (`api/app/Model/Branch.php:L248-L249`); saving the location replaces the whole list (`api/app/Controller/BranchesController.php:L130-L135`). A member's answers are stored on the member (`api/app/Model/User.php:L374-L376`) at registration, and staff or the member can save them later (`api/app/Controller/UsersController.php:L3603-L3632`). The question list has no type in the model beyond "array": the kinds of question a location may ask are decided by the front end. This is the nearest thing to a custom form in the analysed code.

**Where a registration came from** is recorded as a source: dashboard, kiosk, member app, staff app, web portal, import, member transfer, Zapier, class aggregator and a few technical values (`api/app/Glofox/Http/Source.php:L28-L40`, `users/cmd/users/internal/users/register_sources.go:L5-L19`). In the `users` service, a registration that names no lead status starts as "warm" when it comes from the dashboard or the staff app and as "lead" otherwise (`users/cmd/users/internal/leads/service.go:L191-L202`, `users/cmd/users/internal/users/register_sources.go:L41-L44`).

How consent given on this form is stored is in [07](07-consent-management-deep-dive.md) and [18](18-users-auth-and-audience-services.md).

### B.4 Leads and where they came from

A lead is a user record with lead fields. Creating one through the leads route hands over to the same save as a registration (`api/app/Config/routes/2.1/leads.php:L29-L39`, `api/app/Glofox/Domain/Leads/Http/LeadsController.php:L212-L230`).

| Field | Values or source | Evidence |
|---|---|---|
| Status | Thirteen values, among them lead, warm, cold, trial, tour, member, not answered and not interested | `api/app/Glofox/Domain/Leads/Status.php:L23-L35` |
| Contact source | Referral, phone in, internet, walk in | `api/app/Glofox/Domain/Leads/Enums/LeadsContactSources.php:L11-L14` |
| Marketing source, with details and a code | Chosen from the location's list, or free text | `api/app/Glofox/Domain/Leads/UseCase/UpdateLeadSourcesData.php:L29-L63`, `api/app/Glofox/Domain/Leads/Enums/LeadSchemaFields.php:L11-L20` |
| Medium | A fixed list of ten, such as paid search, organic social, email, referral and direct | `api/app/Glofox/Domain/Leads/Models/LeadMediumNames.php:L11-L22` |

Source capture at registration is checked only when a flag is on for the location (`api/app/Controller/UsersController.php:L551-L559`). The lists that a form would show come from three read routes, and staff can add marketing sources (`api/app/Config/routes/2.3/leads.php:L7-L53`). In production the marketing-sources path goes to a backend named `tags`, not to the Core API (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1075-L1077`); that service was not analysed.

A change of lead status is published as a "member journey stage changed" event (`api/app/Glofox/Domain/Leads/Services/MemberJourneyPublisher.php:L61-L81`). `automations` uses it to start lead workflows; see [16](16-automations-send-decisions.md), section D. This is the link between a form submission and the first automated message or call task.

Owner of the leads folder: `@glofoxinc/users` (`api/CODEOWNERS:L101`).

### B.5 The bot check

The Core API has a public route that verifies a Google reCAPTCHA token and answers success (`api/app/Config/routes/2.0/recaptcha.php:L5-L15`, `api/app/Glofox/Domain/Recaptcha/Http/RecaptchaVerificationController.php:L23-L32`). The verifier is used by that route and nowhere else in the Core API (search for the class name outside tests: the controller and the class itself). The registration and lead routes do not ask for a token. So the check protects a form only if the front end calls it first and then decides to submit; the server does not tie the two together. PARTIALLY VERIFIED, because the front ends were not analysed. Owner: `@glofoxinc/users` (`api/CODEOWNERS:L116`).

### B.6 Cancellation requests

When a member asks to cancel a membership or an add-on, `automations` sends an email at once.

| # | Step | Evidence |
|---|---|---|
| 1 | One of two commands arrives on the instant-actions queue | `gf-app-infra/modules.tf:L1596-L1609`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/instant_actions/InstantActionSubtype.java:L10-L14` |
| 2 | The handler reads the member, location, membership or add-on, the reason the member gave and the time of the request | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/RouteInstantActionEventCommandHandler.java:L109-L134` |
| 3 | A fixed template is loaded from the service's own files, one for memberships and one for add-ons. Both are marked as not marketing | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/InstantActionTemplateLoader.java:L16-L20`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/InstantActionTemplateLoader.java:L41-L52`, `automations/executors/src/main/resources/templates/membership_cancellation_request_email.json:L2-L10`, `automations/executors/src/main/resources/templates/add_on_cancellation_request_email.json:L2-L10` |
| 4 | The location's email address is added in copy, and the request date, time and reason are filled in | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/instant_actions/EmailInstantActionExecutor.java:L45-L50`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/instant_actions/EmailInstantActionExecutor.java:L131-L140` |
| 5 | The email goes **to the member**, as a system email, through the usual email command | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BaseEmailActionExecutor.java:L112-L118`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BaseEmailActionExecutor.java:L153-L162`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/instant_actions/EmailInstantActionExecutor.java:L142-L145` |

The wording tells the member that the request was received and that the studio has been notified. The studio's only notice is its copy of that email. The templates are files in the repository: a location cannot edit them, and they are in English only.

**What publishes the two commands was not found.** A search of the Core API, the `users` service, `gopkg`, the `glofox` monorepo and the shared contract library found the command names only in `automations` and in the queue definition. The form on which the member writes the reason is therefore in a service or front end outside the analysed repositories. See [30 §27](30-unknowns-and-gaps.md).

### B.7 Services and pages seen by name whose code was not provided

Six services or pages appear by name in route tables, infrastructure definitions or calls and carry part of these flows, but their code was not among the analysed repositories, so what they do is known only from the names and settings below.

| Service | Evidence that it exists | What it probably holds, and what is unknown |
|---|---|---|
| Sign-up | A public prefix `/signup-api/v3/` (`gf-v3-infra/modules/http-api-gateway/main.tf:L205-L218`) | Whether sign-up forms post here or to the Core API |
| GoHighLevel integration | Five production routes, among them a sign-in callback and a webhook path, to a backend named `integrations-ghl` (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1355-L1374`); one topic and one queue (`gf-app-infra/modules.tf:L3257-L3276`) | What is exchanged with that marketing and CRM product. It is a place where forms, chat or calls could reach Glofox from outside; nothing in the analysed code confirms that |
| External CRM integrations | A public prefix (`gf-v3-infra/modules/http-api-gateway/main.tf:L682-L707`); three topics and four queues for users, memberships, visits and consent (`gf-app-infra/modules.tf:L2374-L2446`); one alarm on a failure to publish a member sync (`gf-cloudwatch-alarms/modules.tf:L2216-L2230`); an event in the shared contract for a user created in a third-party system, with consent (`communications/vendor/github.com/glofoxinc/message-libs-go/messages/crmintegrations/crmIntegrationUserCreatedV1.go:L9-L49`) | Which CRM products, and how a lead or its consent created there reaches a Glofox member record |
| Integrators API | A public prefix `/integrators-api/` (`gf-v3-infra/modules/http-api-gateway/main.tf:L862-L867`) | What partners can read and write |
| `tags` | The backend for a location's marketing sources in production (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1075-L1077`) | The contract library names it together with task management |
| Agreement viewer | A redirect target chosen by the Core API (`api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L376-L392`) | The page a member signs on |

No consumer of the third-party user event was found in the analysed repositories (section H, row 6: outside vendored code and infrastructure definitions, only two tracer names matched).

Two more services of this kind belong to other areas: task management in [09](09-in-app-deep-dive.md), section B.4, and the live class link service in [12](12-video-deep-dive.md), section B.2. [30](30-unknowns-and-gaps.md), §21 and §24 to §26, holds the open questions about all eight.

## C. Where it touches the send paths

| Flow | Channel used | Consent treatment | Template source |
|---|---|---|---|
| Signature request and signed confirmation | Email, transactional | Transactional | Location's override or the platform default |
| Cancellation request | Email, system type, from `automations` | Marked as not marketing, so the marketing consent check is skipped (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/BaseEmailActionExecutor.java:L82-L92`) | Fixed file in `automations` |

## D. Sequence diagrams

### D.1 A member signs an agreement

The steps and their evidence are in section B.1.

```mermaid
sequenceDiagram
    participant M as Member
    participant C as Core API
    participant E as Agreements service
    participant P as Document provider
    participant W as Webhook listener
    C->>E: create agreement
    E->>P: create and send document, no provider email
    C->>M: email with signature link
    M->>C: open link, public redirect route
    C->>E: ask for the signing address
    C-->>M: redirect to viewer or provider page
    M->>P: sign
    P->>W: webhook
    W->>E: event through topic and queue
    E->>E: check signature, update agreement
    E->>C: state changed, through topic
    C->>M: email, agreement signed
```

### D.2 A member asks to cancel a membership or an add-on

Drawn from the steps in section B.6. What publishes the request was not found in the analysed repositories.

```mermaid
sequenceDiagram
    autonumber
    participant P as Publisher of the request<br/>not found
    participant Q as Instant-actions queue
    participant A as automations
    participant C as communications
    participant M as Member
    participant S as Studio
    P-)Q: one of two cancellation-request commands
    Q->>A: deliver the command
    A->>A: read member, location, membership or add-on, reason and time
    A->>A: load the fixed template and add the location's address in copy
    A->>C: email command, system type, marked as not marketing
    C-->>M: email saying the request was received
    C-->>S: copy of the same email
```

## E. Implementation walkthrough

### Recommended reading order

| Order | File | What to look for |
|---|---|---|
| 1 | `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L258-L409` | Create, status events and the redirect |
| 2 | `gopkg/cmd/electronic-agreements/usecases/events/glofox/event_handler.go:L210-L296` | Agreements created from business events |
| 3 | `gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L96-L126` | Provider webhooks |
| 4 | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php:L76-L172` | The two signature emails |
| 5 | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/RouteInstantActionEventCommandHandler.java:L49-L134` | Cancellation requests |

## F. Limitations visible in code

Read from code and definitions. Nothing was tested or called.

| Limitation | Evidence | Why it matters |
|---|---|---|
| The link in a signature email names the member, the location and the document, and carries no token. The route behind it is public and its request class reads nothing else | `api/app/Glofox/Domain/ElectronicAgreements/Services/AgreementRedirectUrlGenerator.php:L31-L38`, `api/app/Glofox/Domain/ElectronicAgreements/Http/RedirectToAgreementRequest.php:L10-L33`, `api/app/Config/routes/2.2/electronic_agreements.php:L103-L113`, `api/app/Glofox/Http/Requests/Middlewares/AllowPublicRoutes.php:L46-L48` | Whoever holds those three identifiers reaches the redirect for that member's agreement. What the viewer or the provider asks for next was not visible. Worth a review by the owning team |
| The webhook listener in `gopkg` publishes whatever it receives for any integration name. Checking is left to each consumer. The agreements consumer does check | `gopkg/cmd/webhooks/usecases/listener.go:L62-L97`, `gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L120-L126` | A new consumer that forgets the check would accept forged events. The agreements service also keeps an older direct route for the provider, marked as deprecated (`gopkg/cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go:L253-L258`) |
| The bot check is a separate call that the server never requires | Section B.5 | A script that posts straight to the registration route is not stopped by it |
| A cancellation request produces one email to the member with the studio in copy. No task, no in-app notice and no retry beyond the queue's own were found | Section B.6 | If the studio's address is wrong or the email is filtered, the request can go unseen. Some jurisdictions set rules for how a cancellation must be acknowledged; whether this flow meets them is a legal question that code cannot answer |
| The SMS consent wording is a free text per location and can be empty; no link from a consent record to the wording shown was found | Section B.2 | Proof of what a member agreed to depends on it |

## G. Ownership evidence

| Area | Team handle | Evidence |
|---|---|---|
| Electronic agreements, waivers and terms in the Core API | `@glofoxinc/agreements` | `api/CODEOWNERS:L84`, `api/CODEOWNERS:L129` |
| Leads, bot check | `@glofoxinc/users` | `api/CODEOWNERS:L101`, `api/CODEOWNERS:L116` |
| Registration in the `users` service | `@glofoxinc/users` | `users/CODEOWNERS:L1-L2` |
| `automations`, including the cancellation emails | `@glofoxinc/connect` | `automations/.github/CODEOWNERS:L1` |
| Agreements service and webhook listener in `gopkg` | Not identified: the repository has no `CODEOWNERS` file | Not applicable |
| The services in section B.7 | Not identified | Not applicable |

The agreements alarms report to a topic named for a platform squad (`gf-cloudwatch-alarms/modules.tf:L2156`). An alarm topic's name is a hint about who is paged, not evidence of who owns the code.

## H. Not found, and what was searched

**Not found.** A form builder, lead-capture or enquiry forms as server-side objects, custom fields on a member beyond the question list, health questionnaires, surveys, satisfaction or recommendation scores, feedback requests after a class, and the form and survey vendors searched by name. Searches: rows 1 to 4 below.

Scope of every search: the thirteen Glofox repositories at the pinned commits; vendored code, package folders, lock files, build output, test fixtures and the `semantic-index` folders left out; letter case ignored. "Hits" names what matched, so that a reader can judge the search.

| # | Topic | Words searched | Hits |
|---|---|---|---|
| 1 | Lead forms | lead capture, web form, lead form, contact form, enquiry form, inquiry form | 2 files, a false match on "contact format" |
| 2 | Custom forms | custom field, form builder, form field, form submission, questionnaire, par-q, health question, intake form | 24 files: custom fields of an issue tracker client in `gopkg`, registration fields of a payment provider, form fields of the document provider |
| 3 | Surveys | survey, nps, net promoter, csat, typeform, jotform, feedback request | 3 files: an example sentence in the moderation prompt, and false matches inside a method name |
| 4 | Health and emergency | emergency_contact, medical, health_questionnaire | 55 files, all for the emergency contact field in section B.3 |
| 5 | Publisher of the cancellation commands | The two command names | 4 files: three in `automations`, and the queue definition |
| 6 | Consumers of third-party user events | crmintegration, and crm integration with any separator | 14 files: infrastructure, gateway and alarm definitions, one repository guidance file, and two tracer names that reuse a repository name. No application code |

The searches were run in one script, and the counts above are from that run.

Not read:

| Item | Status |
|---|---|
| The front ends: dashboard, member app, staff app, web portal, kiosk | Not among the analysed repositories. Every statement here about a form is about what a server accepts |
| The agreements service beyond the paths above: healing, transfer, history, reports, imports of old agreements | Listed, not read |
| The rest of the Core API `Leads` and `Interactions` folders: search filters, exports, the summary | Listed, not read |
| The services in section B.7 | Not provided |
| What the document provider stores, and its account settings | Not visible in code |
| `gymsales` | Not searched for these areas. It is another product; [19](19-gymsales-side-of-whatsapp.md) covers the WhatsApp path only. Whether that product has chat, call or form features is outside this package |

## I. IPS template: the features this area touches

The IPS requirements template has six features: SMS, email, push notifications, WhatsApp, communication templates and consent management. Form-related communication is not one of them. The rows below are repeated from [33](33-ips-template-prefill-glofox.md), section "Outside the six features of the template", and say where this area would show up if the team fills in the template.

| Area | What Glofox has | Template feature it touches |
|---|---|---|
| Electronic agreements | Signature request and signed confirmation, sent by Glofox; signing at a document provider | Email and communication templates. The provider is not a messaging provider |
| Waivers and terms | Texts a member accepts, one of them for SMS marketing | Consent management: it is the wording shown at capture |
| Registration and lead forms | Fields, a location's own questions, lead sources, a bot check | Consent management: where consent is first given |
| Cancellation request | One fixed email to the member with the location in copy | Email and communication templates |
