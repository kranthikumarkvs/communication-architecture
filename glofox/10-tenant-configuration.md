# 10 — Tenant configuration

Confidence for this document: CONFIRMED unless a row says otherwise.

**Update of 18 December 2026.** Settings found in the added repositories are included: where a member's device is written, what GymSales holds for WhatsApp, the mailing-list and partner settings that `notifier-pusher` reads, audiences, and the infrastructure switches that differ between environments. Changed rows are marked "18 Dec".

## 1. The tenancy model as the code sees it

| Level | Field in code | What it means | Evidence |
|---|---|---|---|
| Namespace | `namespace` | A brand or white-label grouping. Decides which mobile app bundle and APNs certificate are used | `communications/cmd/communications/internal/model/location.go:L13-L27` |
| Corporate group | `corporate_id` | A franchise or multi-location customer. Used for exceptions: own email domain, shared SMS short codes, sender-type allow-list, consent schema rule, WhatsApp allowance scope | `communications/cmd/communications/internal/model/location.go:L17` |
| Location | `location_id`, called `branch_id` in older code | The unit almost every setting is keyed on. Stored in the `branches` collection | `communications/cmd/communications/internal/model/location.go:L44-L46` |
| Member | `user_id` | Belongs to a location. Holds contact details, device and consent | [11](11-data-storage-and-models.md) |

"Location", "branch" and "studio" mean the same thing in different parts of the code.

Number of tenants, countries served and customer names are not derivable from source.

## 2. How the tenant is identified and enforced

| Path | How the tenant is known | Enforcement | Evidence |
|---|---|---|---|
| Public HTTP API with a body | `location_id` in the JSON body | Must equal the branch in the caller's JWT. Glofox staff tokens bypass the check | `communications/pkg/http/middleware/authorization.go:L145-L195` |
| Public HTTP API with a path parameter | Location in the URL | Same rule against the URL | `communications/pkg/http/middleware/authorization.go:L110-L143` |
| Internal HTTP API | Whatever the caller sends | Shared API key only. The caller is fully trusted | `communications/pkg/http/middleware/authorization.go:L202-L223` |
| Commands on the queue | `location_id` and `user_id` in the command | None in the consumer. The member is then fetched from the Core API with the location header, which rejects a member that does not belong | `communications/cmd/communications/internal/member/client.go:L59-L123` |
| Provider webhooks | Location ID in the URL or sender reference in the body | Provider signature (see [14](14-security-and-compliance.md)) | `communications/cmd/communications/internal/usecases/webhook/handler.go:L106-L117` |
| Logs and traces | `glofox.context.branch.id`, `glofox.context.branch.namespace` | — | `communications/pkg/observability/log.go:L11-L28` |

Anyone who can publish to the commands topic can send as any location. Access to that topic is an infrastructure control outside these repositories.

## 3. Per-tenant configuration inventory

### SMS

| Setting | Stored in | Set by | Evidence |
|---|---|---|---|
| SMS feature on or off | Core DB `branches.features.message.sms.enabled` | Toggled by `communications` when configuration is created; Desk has enable routes | `communications/cmd/communications/internal/model/location.go:L28-L42`, `communications/cmd/communications/internal/location/client_impl.go:L188`, `gopkg/cmd/desk/usecases/sms/http.go:L38-L110` |
| Twilio sub-account, auth token, messaging service IDs, sender type | Core DB `message_configs` | `communications` internal API, called from Desk | `communications/cmd/communications/internal/usecases/messageconfiguration/handler.go:L54-L61`, `gopkg/cmd/desk/usecases/communications/http.go:L24-L45` |
| Regulatory bundles, toll-free verification, A2P brand and campaign, alpha sender registration | Desk DB `twilio_bundles` | `communications` provisioning and Twilio callbacks | `communications/cmd/communications/internal/model/twilio_bundles.go:L11-L41` |
| Country rules (needs phone number, two-way, validations) | Desk DB `sms_country_configurations` | Data; no writer found in these repositories | `communications/cmd/communications/internal/model/sms_country_configs.go:L3-L12` |
| Credit balance | Core DB `message_credits` | Top-ups through Horus and Desk; debits by `communications` and Horus | `communications/cmd/communications/internal/repo/send_sms/repo.go:L29-L56`, `horus/app/src/messages/domain/messageCreditManager.ts:L13-L35` |
| Monthly credit subscription | Desk DB `sms_credit_subscriptions` | Desk | `gopkg/cmd/desk/domain/sms_credit_subscription.go:L16-L27` |
| Opt-out and standard-rates wording | Core API dictionary, per location | Written when configuration is copied; editable through Core API | `communications/cmd/communications/internal/dictionary/client.go:L29-L40` |
| Member phone number in international format (18 Dec) | Core DB `users.metadata.twilio.phone_number` | The `users` service at registration, from the phone number and the country of the member or the location. This is the field `communications` reads for SMS | `users/cmd/users/internal/users/phone_number.go:L10-L33`, `users/cmd/users/internal/users/phone_number.go:L37-L52` |
| Credentials for the older Horus SMS path (18 Dec) | The same `message_configs` record, read by `notifier-pusher` over an internal `communications` route. If the location has none, default credentials from the runtime's own environment are used | Same as the row above; the defaults are deployment secrets | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L123-L169`, `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L62-L94` |

### Email

| Setting | Stored in | Set by | Evidence |
|---|---|---|---|
| From-name | Location name; fixed platform name for system mail | Location profile | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L236-L247` |
| Reply-to | Location email, or addresses supplied in the command | Location profile or sender | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L274-L303` |
| Sending domain and SendGrid sub-user | **Source code**, keyed by three corporate IDs | Engineering change and deployment | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L20-L40`, `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210` |
| Transactional template overrides | Core DB `transactional_messages`, per location | Staff through the messages API | `communications/cmd/communications/internal/model/transactional_message.go:L18-L33` |
| Unsubscribe confirmation page | Feature flag per location | Flag service | `communications/cmd/communications/internal/usecases/unsubscribe/handler.go:L69-L87` |
| Automation email templates | `automations` DB `email_templates` | Staff in the automation editor | [20](20-communication-templates-deep-dive.md) |

### Push

| Setting | Stored in | Set by | Evidence |
|---|---|---|---|
| App bundles per namespace | Core DB `clients` | Not traced | `communications/cmd/communications/internal/repo/clients/repo.go:L18-L29` |
| APNs certificate per bundle or namespace | S3 | Desk mobile-apps tooling | `gopkg/cmd/desk/usecases/mobileapps/service.go:L80-L87` |
| Android uses FCM | Core DB `branches.android_uses_fcm` | Not traced | `communications/cmd/communications/internal/model/location.go:L18` |
| Member device (18 Dec) | Core DB `users.device`, one device per member | Member app through `push-notifications`; written by the standard consumer of the `users` service, newest registration wins | [05](05-push-notifications-deep-dive.md), `users/cmd/users/internal/device/internal/repository/repository.go:L40-L71` |

### WhatsApp

| Setting | Stored in | Set by | Evidence |
|---|---|---|---|
| Enabled for a location (18 Dec) | GymSales (another product), read through a status call and cached. In GymSales it is a switch on the company plus a WhatsApp number, and the company is linked to the Glofox location identifier | GymSales administrators | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L147-L162`, `gymsales/app/models/company.rb:L614-L616`, `gymsales/app/controllers/api/v1/outbound_messages_controller.rb:L30-L38` |
| WhatsApp number and its Twilio sub-account (18 Dec) | GymSales | Bought from inside GymSales; needs a Twilio sub-account. A country default number is used when the company has none | `gymsales/app/controllers/companies_controller.rb:L156-L165`, `gymsales/app/services/message_sender/whatsapp.rb:L20-L28` |
| Delivery status sent back to Glofox (18 Dec) | A feature switch per company in GymSales | Not traced | `gymsales/app/services/glofox_whatsapp_status_forwarder.rb:L27-L39` |
| WhatsApp channel in the consent schema | Communications DB | Schema assignment | `communications/cmd/communications/internal/usecases/consent/location_consent_service.go:L302-L319` |
| Monthly allowance (location, corporation or default) | Communications DB `message_allowances` | **No writer found** in these repositories | `communications/cmd/communications/internal/repo/message_allowances/repo.go:L29-L39` |
| Overage mode | Communications DB `message_overage_settings` | Staff through the overage API | `communications/cmd/communications/internal/usecases/whatsapp/overage/apihandler.go:L16-L46` |
| Templates (18 Dec) | GymSales, per company and channel, with a manual approval flag and the provider's content identifier | GymSales administrators | [06](06-whatsapp-deep-dive.md), [28](28-gymsales-side-of-whatsapp.md), section E |

### Consent

| Setting | Stored in | Set by | Evidence |
|---|---|---|---|
| Schema assigned to a location | Communications DB `location_consent_schemas` | Internal API and command-line jobs | `communications/cmd/communications/internal/usecases/consent/apihandler.go:L51-L71` |
| Schema definitions and consent wording | Communications DB `consent_schemas` | Data only. The repository is read-only; no authoring API found | `communications/cmd/communications/internal/repo/consent_schemas/repo.go:L26` |
| Country to schema mapping | Source code | Engineering change | `communications/cmd/communications/internal/usecases/consent/service.go:L132-L139` |

### Integrations, partners and audiences (added 18 December 2026)

| Setting | Stored in | Set by | Evidence |
|---|---|---|---|
| Mailing list: list identifier and API key | Core DB, on the location record | An administrator of the location, or platform staff, through a Core API route. Saving also starts a bulk push of the location's users to the list | `api/app/Glofox/Domain/Integrations/Http/Requests/BulkUpdateMailchimpRequest.php:L13-L43`, `api/app/Glofox/Domain/Integrations/Http/IntegrationsController.php:L39-L62` |
| Mailing list: webhook signing secret | Core DB, on every location that uses the list | Written by `notifier-pusher` when it creates the webhook. A value sent by a client is discarded | `glofox/packages/notifier-pusher/src/Infra/MongoDB/MongoDBBranchRepository.ts:L49-L68`, `api/app/Glofox/Domain/Integrations/Http/IntegrationsController.php:L79-L92` |
| Partners that receive events: the namespaces they cover, the event types they subscribed to, a signature salt | Core DB `integrators` | Not traced | `glofox/packages/notifier-pusher/adr/0001_purpose.md:L26`, `glofox/packages/notifier-pusher/src/Domain/Task/TriageV2GenericWebhookForwarder.ts:L75-L94` |
| GymSales member sync for a namespace | Core DB `integrators`, an entry for GymSales that lists the namespace | Not traced | `glofox/packages/notifier-pusher/src/Domain/Task/GymSalesUserNotify.ts:L55-L121` |
| Audiences: saved filter sets per location, plus defaults shared by all | The `audiences` service, collection `audiences` | Staff through the audiences API | `member-aggregate/cmd/audiences/domain/audience_response.go:L3-L18`, `member-aggregate/cmd/audiences/api/audiences.go:L66-L87`, `member-aggregate/cmd/audiences/repository/audiences_repository.go:L56-L64` |

### Forms, agreements and online classes (second pass of 18 December 2026)

| Setting | Stored in | Set by | Evidence |
|---|---|---|---|
| Waiver and terms texts by type, the SMS consent wording among them | Core DB, per location | Staff, through the Core API. The waiver and the membership-purchase text are also written to the agreements service | `api/app/Model/TermsCondition.php:L62-L65`, `api/app/Controller/TermsConditionsController.php:L149-L231` |
| Agreement documents and their versions, one per trigger | Agreements service | Staff | `api/app/Config/routes/2.2/electronic_agreements.php:L7-L135`, `gopkg/cmd/electronic-agreements/usecases/agreement.go:L104-L127` |
| Whether each of the three agreement emails and the online class confirmation is enabled | Core DB, with the other transactional templates | Staff | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php:L90-L96` |
| Registration questions | Core DB, on the location record; saving replaces the whole list | Staff | `api/app/Model/Branch.php:L248-L249`, `api/app/Controller/BranchesController.php:L130-L135` |
| Marketing sources for leads | Per location; in production the path goes to a backend named `tags`, which was not analysed | Staff | `api/app/Config/routes/2.3/leads.php:L7-L29`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1075-L1077` |
| The online room that makes a class an online class | Core DB, one room per location, created when the location is created | The Core API, through the installer service | `api/app/Glofox/Domain/Branches/UseCase/InstallGlofoxDigital.php:L23-L31`, `gopkg/cmd/live-stream-installer/interfaces/command/create_online_facility_command.go:L31-L45` |
| An address for a stream held elsewhere, per class | Core DB, on the class | Staff, when a class is saved | `api/app/Glofox/Domain/Events/Requests/UpsertEventRequest.php:L34` |

Flows: [32](32-video-deep-dive.md) and [33](33-forms-deep-dive.md).

## 4. Tenant-specific logic written into code

These are the places where a customer or region is named in source. Each one is a migration consideration, because a shared platform would need the rule as data.

| Rule | Where | Evidence |
|---|---|---|
| Three corporate groups send email from their own domain through their own SendGrid sub-user; one of the three is a placeholder | `communications` | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L20-L40` |
| Four SendGrid webhook verification keys, three tied to those corporate groups | `communications` | `communications/cmd/communications/init.go:L394-L401` |
| One corporate group in New Zealand shares a Twilio account and short codes; its Twilio identifiers are constants in source | `communications` | `communications/cmd/communications/internal/repo/configuration/repo.go:L24-L30`, `communications/cmd/communications/internal/repo/configuration/repo.go:L132-L154` |
| Mixed (A2P) SMS senders are allowed only for two named corporate groups, and only in the United States and Canada | `communications` | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L160-L163`, `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L293-L308` |
| Consent schema by country, with a corporate exception for New Zealand | `communications` | `communications/cmd/communications/internal/usecases/consent/service.go:L132-L150` |
| Two customer namespaces are excluded from standard push when a flag is on, because that customer has its own app | `communications` (`push-notifications`) | `communications/cmd/push-notifications/usecases/notification/custom_app_skip.go:L52-L59` |
| Country availability for SMS sender types | `gopkg` | `gopkg/pkg/clients/sms/domain/sms-config.go:L36-L60` |
| Blocked recipient email domains | Environment variable | `communications/cmd/communications/config/config.yaml:L79` |

## 5. Feature flags

Flags are evaluated per location through the internal flag service (Iris).

| Flag key | Effect | Evidence |
|---|---|---|
| `is-content-moderation-enabled` | Turns on the moderation call | `communications/pkg/flag/interfaces/flags.go:L8` |
| `is-comms-background-process-disabled` | Kill switch for the bulk consent job | `communications/pkg/flag/interfaces/flags.go:L9`, `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L555-L560` |
| `is-gymsales-whatsapp-check-enabled` | Makes WhatsApp visible in the consent schema only when GymSales reports it enabled | `communications/pkg/flag/interfaces/flags.go:L10` |
| `is-unread-sms-conversations-enabled` | Unread tracking for SMS conversations | `communications/pkg/flag/interfaces/flags.go:L11` |
| `is-unread-whatsapp-conversations-enabled` | Unread tracking for WhatsApp conversations | `communications/pkg/flag/interfaces/flags.go:L12` |
| `are-twilio-notify-services-creation-enabled` | Creates Twilio Notify services during SMS provisioning. These are the services the older Horus path sends through ([26](26-notifier-pusher-and-horus-sms.md)) | `communications/pkg/flag/interfaces/flags.go:L13` |
| `is-custom-app-push-skip-enabled` | Custom-app exclusion for push | `communications/pkg/flag/interfaces/flags.go:L14` |
| `is-unsubscribe-confirmation-page-enabled` | Confirmation page on unsubscribe `GET` | `communications/pkg/flag/interfaces/flags.go:L15` |

Flag values per location live in the flag service and were not inspected.

Switches found in the services and infrastructure read on 18 December 2026:

| Switch | Where it is evaluated | Effect | Evidence |
|---|---|---|---|
| `is-mailchimp-webhook-url-without-secret-enabled` | `notifier-pusher`, per location | Registers the mailing-list webhook address without the shared secret in its query string | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpWebhookCreate.ts:L97-L109` |
| A per-company status switch in GymSales | GymSales | Sends WhatsApp delivery statuses to Glofox | `gymsales/app/services/glofox_whatsapp_status_forwarder.rb:L27-L39` |
| Priority email queue creation | Infrastructure definition, per environment | The queue exists in production and development, not in staging | `gf-app-infra/configs/platform.tfvars:L142`, `gf-app-infra/configs/development.tfvars:L60` |
| Priority email consumer | Deployment variable of `communications` | On in production | `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L40` |
| Topic archive | Infrastructure definition, per environment | On in production | [24](24-messaging-infrastructure-and-alerting.md), section F |

These are environment or product switches, not settings a customer can change.

Switches found in the second pass of 18 December 2026:

| Switch | Where it is evaluated | Effect | Evidence |
|---|---|---|---|
| `glofox-live` | The Core API and `communications` template lists, per location | Shows the online class booking confirmation template to staff | `api/app/Glofox/Domain/Transactional/Filters/OnlineBookingConfirmationTemplateFilter.php:L26-L39`, `communications/cmd/communications/internal/usecases/messages/identifiers.go:L27` |
| `electronic-agreements` | The `communications` template list; the Core API checks enrolment before it creates or sends an agreement | Shows the agreement templates; lets the agreement actions run | `communications/cmd/communications/internal/usecases/messages/identifiers.go:L28`, `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L195-L197` |
| A flag for parental signature | Core API, per location | A child's signature request goes to the parent | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php:L76-L82` |
| A flag for the agreement viewer | Core API, per location | The signature link leads to a viewer in place of the provider's page | `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L376-L392` |
| A flag for lead source capture | Core API, per location | Lead source fields are validated at registration and when a lead is created | `api/app/Controller/UsersController.php:L551-L559`, `api/app/Glofox/Domain/Leads/Http/LeadsController.php:L221-L224` |
| The document provider's own emails | Agreements service, per stage | Off in every stage file | `gopkg/infra/configs/plat.json:L34` |
| Live class link topic and queue | Infrastructure definition, per environment | Not created in eight test environments | `gf-app-infra/configs/bartik.tfvars:L34-L35` |

## 6. Environment-level configuration

Service-wide settings for `communications` come from one YAML file overlaid with environment variables (`communications/cmd/communications/config/config.go:L18-L50`). Secrets are referenced by secrets-manager path in the deployment variable files, not stored in the repository.

| Group | Keys | Evidence |
|---|---|---|
| HTTP and auth | JWT key, verify flag, leeway; internal API key | `communications/cmd/communications/config/config.yaml:L1-L11` |
| SendGrid | Host, sub-user API keys, webhook verification keys | `communications/cmd/communications/config/config.yaml:L28-L39` |
| Core API | Host and API key | `communications/cmd/communications/config/config.yaml:L50-L52` |
| Caches | Location, WhatsApp status, client bundles | `communications/cmd/communications/config/config.yaml:L58-L67` |
| AWS | SNS and SQS endpoints, attachment bucket | `communications/cmd/communications/config/config.yaml:L68-L76` |
| Email rules | Blocked domains; unsubscribe enabled, host, salt, mail-to | `communications/cmd/communications/config/config.yaml:L79-L84` |
| MongoDB | Three database names | `communications/cmd/communications/config/config.yaml:L85-L96` |
| BeeFree, Azure OpenAI, Iris, GymSales, Slack, Twilio | Hosts and credentials | `communications/cmd/communications/config/config.yaml:L97-L118` |
| Runtime switches | Consumers enabled; priority email consumer enabled | `communications/cmd/communications/internal/runtimeflags/flags.go:L8-L30` |

Seven deployment environments have variable files: `development`, `environment`, `feature`, `platform`, `staging`, `starwars`, `terminator` (`communications/.circleci/deployment-config/communications/platform.tfvars:L4-L9` for the production-like one). All are in one AWS region in these files. Whether other regions exist is not visible. Queue, topic, bucket and alarm settings per environment come from the infrastructure repositories and are described in [24](24-messaging-infrastructure-and-alerting.md).

## 7. Onboarding a location for SMS, as far as code shows

```mermaid
sequenceDiagram
    participant O as Operator in Desk
    participant D as gopkg desk
    participant C as communications internal API
    participant T as Twilio
    participant M as MongoDB
    participant K as Core API
    participant S as Slack
    O->>D: enable SMS for studio, choose sender type
    D->>C: POST configuration sms locations id
    C->>T: create sub-account
    C->>T: create messaging services with inbound URL
    opt United States or Canada
        C->>T: buy toll-free numbers, create event stream
    end
    C->>M: save message_configs and twilio_bundles
    C->>K: toggle SMS feature, write dictionary words
    opt a save failed
        C->>S: alert, sub-account may be closed
    end
    T-->>C: later callbacks: verification, registration status
```

Evidence: `gopkg/cmd/desk/usecases/communications/http.go:L24-L45`, `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L233-L272`, `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L310-L365`, `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L545-L558`.

The registration steps that follow (regulatory bundles, toll-free verification, A2P brand and campaign, alpha sender) are covered in [03](03-sms-deep-dive.md).

## 8. Not found

| Item | Status |
|---|---|
| A self-service screen for customers to configure sender IDs or domains | NOT FOUND. Front ends were not provided |
| Per-tenant rate limits or send quotas for email, SMS or push | NOT FOUND. WhatsApp has a monthly allowance; SMS has a credit balance. `automations` caps the recipients of one workflow trigger run, with platform-wide values and not per tenant ([23](23-automations-send-decisions.md), section G) |
| Per-tenant data residency or region routing | NOT FOUND, also in the gateway and infrastructure repositories read on 18 December: a route chooses its backend by path and, for some routes, by HTTP method, never by tenant (`gf-routing-infra/modules/http-apigw-routes/variables.tf:L6-L17`; [25](25-gateway-routing-and-exposure.md)) |
| Per-tenant throttling at the gateway | NOT FOUND. The public gateway has one default throttle for all callers ([25](25-gateway-routing-and-exposure.md), section C) |
| Per-tenant provider choice | NOT FOUND |
