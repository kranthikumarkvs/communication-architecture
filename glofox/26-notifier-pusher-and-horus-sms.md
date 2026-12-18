# 26 — notifier-pusher and the Horus SMS path

*Added on 18 December 2026. `notifier-pusher` is a package in the `glofox` repository, which was not part of the first analysis.*

*Second pass of 18 December 2026: the Intercom tasks were read. They copy staff and location records to a support tool for studio staff and skip members. One task of the booking-partner runtime was also read. See [30](30-chat-deep-dive.md), section B.2, and [32](32-video-deep-dive.md), section B.1.*

Confidence for this document: CONFIRMED for what the code and deployment files contain. Whether a path carries traffic today cannot be read from code; that limit is stated where it applies.

## A. What this document settles

1. **`notifier-pusher` is not a notification sender in the usual sense.** It turns internal events into calls to outside systems: partner webhooks, a mailing-list provider, a support tool for studio staff, the GymSales system, and Twilio for SMS. It sends no email and no push message. This answers gap §1 in [17](17-unknowns-and-gaps.md).
2. **The Horus SMS path is complete and deployed.** Horus publishes an event, `notifier-pusher` picks it up and calls **Twilio Notify**. Two containers are configured for that step in production.
3. **The caller of the Horus refund route is `notifier-pusher`.** It reports a failed Twilio call so that Horus can refund the credits.
4. **`notifier-pusher` is part of a two-way link with a mailing-list provider that changes consent.** It registers a webhook at the provider, and the Core API receives it: a subscribe or unsubscribe at the provider becomes email consent on or off in Glofox. A bulk sync in `notifier-pusher` can write the same thing.
5. **It does not consume the push event to send a push.** It only forwards that event to partners that subscribed to it.

Booking confirmations, reminders and other transactional messages are not produced here. The first version of this package suspected they were; they are started in the Core API instead (see [04](04-email-deep-dive.md), section C.7).

## B. What it is

| Fact | Evidence | Type |
|---|---|---|
| Package `@glofoxinc/notifier-pusher`, described as an "External services notifier" that pushes data to third parties | `glofox/packages/notifier-pusher/package.json:L2-L4` | Direct code |
| Purpose as decided in 2021: call the APIs of external systems, including SMS through Twilio and a mailing list through Mailchimp | `glofox/packages/notifier-pusher/adr/0001_purpose.md:L16-L22` | Documentation |
| It decides who is interested in an event from an `integrators` collection in the Core database | `glofox/packages/notifier-pusher/adr/0001_purpose.md:L26` | Documentation |
| One code base, several runtimes chosen by an environment variable | `glofox/packages/notifier-pusher/src/kernel.ts:L13-L27`, `glofox/packages/notifier-pusher/src/services.ts:L102-L111` | Direct code |
| Owner: `@glofoxinc/platform` | `glofox/.github/CODEOWNERS:L7` | Configuration |
| Dependencies include the Twilio, Intercom, Redis and MongoDB clients | `glofox/packages/notifier-pusher/package.json:L37-L48` | Configuration |

### B.1 Runtimes

Eight runtime names exist in code (`glofox/packages/notifier-pusher/src/envSchema.ts:L3-L12`). Two of them serve one named customer brand each and are not described further.

| Runtime | Job | Containers in production (start, maximum) | Evidence |
|---|---|---|---|
| Triage | Reads every event, decides who should get it, re-publishes it with a label | 7, 13 | `glofox/.circleci/deployment-config/notifier-pusher-triage/platform.tfvars:L5-L6`, `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L65-L130` |
| Default | Partner webhooks and the GymSales member sync | 2, 12 | `glofox/.circleci/deployment-config/notifier-pusher-default/platform.tfvars:L5-L6` |
| Twilio integration | Sends SMS for the Horus path | 2, 6 | `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L5-L6` |
| Mailchimp integration | Mailing-list sync | 2, 6 | `glofox/.circleci/deployment-config/notifier-pusher-integrations-mailchimp/platform.tfvars:L5-L6` |
| Intercom integration | Copies staff and location records to a support tool for studio staff; members are skipped ([30](30-chat-deep-dive.md), section B.2) | 2, 6 | `glofox/.circleci/deployment-config/notifier-pusher-integrations-intercom/platform.tfvars:L5-L6` |
| A booking-partner runtime and two brand runtimes | Partner-specific | Not read | `glofox/packages/notifier-pusher/src/services.ts:L102-L111` |

A decision record from about December 2024 lists a fourth integration runtime, for "Glofox automated message" (`glofox/packages/notifier-pusher/0003_integrations-refactor.md:L20-L23`, Documentation), and the infrastructure registers a service of that name (`gf-app-infra/variables.tf:L1301`). No runtime of that name exists in the code at the analysed commit, and the one HTTP client that posts an automated message to Horus is registered but used by no task (`glofox/packages/notifier-pusher/src/Infra/Http/HorusMessageHttpClient.ts:L14-L26`; keyword search for the class name finds only its registration). NOT FOUND as a working path.

## C. How an event travels

```mermaid
flowchart LR
    T1(["Application, booking, membership,<br/>services and four more topics"]) --> Q1[["notifier-pusher queue<br/>58 event types"]]
    Q1 --> TR["Triage runtime"]
    TR --> T2(["notifier-pusher-triage topic<br/>label in the event attribute"])
    T2 -->|"TWILIO"| QT[["Twilio integration queue"]] --> RT["Twilio runtime"] --> TW["Twilio Notify"]
    T2 -->|"MAILCHIMP"| QM[["Mailchimp queue"]] --> RM["Mailchimp runtime"] --> MC["Mailing-list provider"]
    T2 -->|"INTERCOM"| QI[["Intercom queue"]] --> RI["Intercom runtime"] --> IC["Support tool for studio staff"]
    T2 -->|"DEFAULT and partner labels"| QD[["Default and partner queues"]] --> RD["Default and partner runtimes"] --> PW["Partner webhooks,<br/>GymSales"]
```

| Step | What happens | Evidence |
|---|---|---|
| 1 | One queue receives 58 event types from eight topics | `gf-app-infra/modules.tf:L641-L654` |
| 2 | The triage runtime registers a handler per event type | `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L65-L130` |
| 3 | For five event types, among them `SMS_TRIGGERED`, a task re-publishes the event once for each of three integrations: Mailchimp, Intercom, Twilio. The label is the integration name in upper case | `glofox/packages/notifier-pusher/src/Domain/Task/TriageIntegrationForwarder.ts:L40-L57`, `glofox/packages/notifier-pusher/src/Domain/Task/DependencyInjection.ts:L348-L364` |
| 4 | The triage topic fans out to one queue per label | `gf-app-infra/modules.tf:L657-L691` |
| 5 | Each runtime reads its own queue and runs its tasks | `glofox/packages/notifier-pusher/bin/cli.ts:L18-L33` |

Step 3 has a consequence: an `SMS_TRIGGERED` event is published three times, once per integration label, and each copy carries the full event. Only the Twilio queue's filter matches the `TWILIO` copy; the other two copies go to runtimes that have no handler for an SMS event.

### C.1 Processing rules

| Rule | Evidence |
|---|---|
| Triage reads up to ten messages per receive; the other runtimes read one, the library default | `glofox/packages/notifier-pusher/src/Infra/triageSqsBatchSize.ts:L1`, `glofox/packages/notifier-pusher/src/Infra/DependencyInjection.ts:L113-L119`, `glofox/packages/eventkit/src/sqs/SQSConsumerFactory.ts:L7-L27` |
| An event handler runs a list of tasks. If any task throws, the handler throws and the message is not acknowledged | `glofox/packages/notifier-pusher/src/Domain/Handler/AbstractEventHandler.ts:L58-L76` |
| A cache remembers which tasks already ran for a message, so a redelivery repeats only the tasks that did not finish. The record expires after 30 days and is removed when all tasks are done | `glofox/packages/notifier-pusher/src/Domain/Handler/AbstractEventHandler.ts:L83-L103`, `glofox/packages/notifier-pusher/src/Infra/Redis/RedisTaskCache.ts:L21-L28` |
| Errors are logged and reported to the monitoring agent | `glofox/packages/notifier-pusher/src/Domain/Handler/DomainEventErrorHandler.ts:L15-L34` |
| Each queue allows three receives, then the message goes to a dead-letter queue | `gf-app-infra/modules.tf:L641-L654`, `gf-app-infra/modules.tf:L657-L691` |
| No alarm is defined on those dead-letter queues | See [24](24-messaging-infrastructure-and-alerting.md), section H.3 |

The task cache is the only per-message duplicate guard found in any of the sending services. `communications` has none (see [12](12-reliability-and-error-handling.md)).

## D. The Horus SMS path, end to end

[03](03-sms-deep-dive.md) could follow this path only as far as the published event. The rest is below.

```mermaid
sequenceDiagram
    autonumber
    participant ST as Staff client
    participant H as horus
    participant C as communications
    participant TR as notifier-pusher triage
    participant TW as notifier-pusher Twilio runtime
    participant P as Twilio Notify
    ST->>H: Send message to selected members
    H->>C: Which of these members allow SMS?
    C-->>H: Consent status per member
    H->>H: Debit credits, save transaction
    H-)TR: SMS_TRIGGERED with phone numbers and text
    TR-)TW: Same event, labelled TWILIO
    TW->>C: Get the location's SMS configuration
    C-->>TW: Account, token and Notify service
    TW->>P: One notification for all phone numbers
    alt Twilio accepts
        P-->>TW: Accepted
        P-)H: Status callbacks per message
    else Twilio call fails
        TW->>H: Report failure
        H->>H: Mark failed, refund credits
    end
```

| # | Step | Evidence |
|---|---|---|
| 1 to 4 | Horus selects members, filters them by SMS consent through `communications`, debits credits and publishes one event | `horus/app/src/messages/services/messageService.ts:L77-L113`, `horus/app/src/messages/types/messageableUserFilter.ts:L67-L87` |
| 5 | The event carries the text, a list of phone numbers and a type, marketing or transactional | `glofox/packages/domain-events/src/event/SMSTriggeredEventPayloadInterface.ts:L3-L12` |
| 6 | Triage re-publishes it with the label `TWILIO` | Section C |
| 7 | The Twilio runtime has one handler and one task | `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L754-L775` |
| 8 | The task asks `communications` for the location's SMS configuration on an internal route, with an API key | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L109-L121`, `glofox/packages/notifier-pusher/src/Infra/Http/CommunicationsHttpClient.ts:L14-L28` |
| 9 | `communications` returns, for each of the transactional, marketing and mixed configurations, the account identifier, the **auth token**, the Notify service identifier and the messaging service identifier | `communications/cmd/communications/internal/usecases/messageconfiguration/handler.go:L59`, `communications/cmd/communications/internal/usecases/messageconfiguration/res.go:L5-L16` |
| 10 | The task picks the mixed configuration if there is one, otherwise by message type, otherwise default credentials from its own environment | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L123-L169`, `glofox/packages/notifier-pusher/src/Domain/Task/DependencyInjection.ts:L434-L458` |
| 11 | It creates **one** Twilio Notify notification with an SMS binding per phone number, the text, and a status callback that points at Horus | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72` |
| 12 | Twilio later calls Horus with delivery statuses | `horus/app/src/messages/routes/nonAuthenticated/messageReports.ts:L43-L73` |
| 13 | If the Twilio call throws, the task logs it and posts the failure to Horus | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L78-L84`, `glofox/packages/notifier-pusher/src/Infra/Http/HorusMessageFailureHttpClient.ts:L14-L32` |
| 14 | Horus marks the transaction failed and refunds the credits | `horus/app/src/messages/routes/apiKeyAuthenticated/v1/messages.ts:L13-L21`, `horus/app/src/messages/services/messageReportsService.ts:L16-L21` |

Production deployment of the Twilio runtime: two containers, up to six, scaled on the length of its queue; it is given the Horus address, the `communications` address and references to default Twilio credentials (`glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L1-L19`, `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L23-L60`, `glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L62-L94`). The Horus routes are published on the production gateway (see [25](25-gateway-routing-and-exposure.md)).

### D.1 The two SMS paths side by side

| Aspect | `communications` path | Horus path |
|---|---|---|
| Entry | `POST /communications/v1/sms/send`, or a `SendSMSV1` command from `automations` | Horus `POST /branches/:branchId/messages` |
| Unit of work | One command per recipient | One event for all recipients |
| Twilio product | Programmable Messaging, through a messaging service | Notify, through a Notify service |
| Consent check | In `communications`, at send time, per recipient | In Horus, before publishing. The sender does not check again |
| Credits | Debited in `communications` just before the Twilio call; refunded if that call fails | Debited in Horus before publishing; refunded when the sender reports a failure |
| Delivery status | Twilio calls `communications` | Twilio calls Horus |
| Attempts | Two receives of the command | The Twilio task catches its own errors, so a failed Twilio call is not retried |
| Duplicate guard | None | Task cache per message |
| Records | `message_transactions` written by `communications` | Transaction written by Horus |

Evidence for the left column is in [03](03-sms-deep-dive.md). Evidence for the right column is in the table above.

### D.2 Which path is live

Both are deployed and both are routed. That is as far as code goes.

| Evidence | Points to |
|---|---|
| `automations` uses only the `communications` path | `communications` for all automated SMS |
| The meeting transcript says SMS sending was centralised in `communications` this quarter (CONTEXT ONLY) | `communications` for manual SMS too |
| The Twilio runtime is configured with two containers in production and has a queue alarm | The Horus path is still operated |
| The Horus message routes are in the production route table | The Horus path is still reachable |

Gap §2 in [17](17-unknowns-and-gaps.md) is narrowed, not closed: the remaining question is a traffic measurement, for example the message count on the Twilio integration queue over 30 days.

### D.3 An external deadline

Twilio's changelog entry of 18 November 2026 says the end-of-life date of Twilio Notify has moved to 31 October 2027, after which requests to the Notify API stop working and SMS sent through it no longer reach users. Source: <https://www.twilio.com/en-us/changelog/twilio-notify-end-of-life-timing-update>, read on 18 December 2026.

This is an external source, not repository evidence, and it was not checked against the Twilio accounts. If it applies, the Horus path stops sending on that date unless it is retired or moved first. `communications` can still create Notify services during SMS provisioning behind a flag (`communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L320-L334`).

## E. Mailing-list sync and consent

A location can connect a list at a mailing-list provider. Three pieces of code keep the two sides in step. Two are in the Mailchimp runtime of `notifier-pusher`; the third is a webhook in the Core API. Together they are the only place found where a provider's subscription state is written into Glofox consent.

| Direction | Trigger | What happens | Evidence |
|---|---|---|---|
| Glofox to the list | New member, member updated | If the location has a mailing-list configuration, the member is created or updated in the list as subscribed or unsubscribed | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L51-L71`, `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserUpdate.ts:L48-L68` |
| Glofox to the list | "Integration updated" with the action "bulk update". The Core API publishes it when the mailing-list settings are saved | Every user of the location is pushed to the list | `api/app/Glofox/Domain/Integrations/Http/IntegrationsController.php:L39-L62`, `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L60-L106` |
| Set-up | "Branch updated" and "integration updated" | `notifier-pusher` creates a webhook on the list for subscribe and unsubscribe events, pointing at a Core API address, and stores the signing secret that the provider returns on every location that uses the list | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpWebhookCreate.ts:L29-L83`, `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpWebhookCreate.ts:L97-L139`, `glofox/packages/notifier-pusher/src/Infra/Http/MailchimpWebhookHttpClient.ts:L15-L51`, `glofox/packages/notifier-pusher/src/Infra/MongoDB/MongoDBBranchRepository.ts:L49-L68` |
| The list to Glofox, at once | The provider calls the Core API webhook on a subscribe or an unsubscribe | For every member with that email address whose location uses that list, email consent is set on for "subscribe" and off for "unsubscribe". The source is recorded as the provider | `api/app/Config/routes/2.2/webhooks.php:L3-L12`, `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L24-L77` |
| The list to Glofox, in bulk | "Integration updated" with the action "sync users" | List members are read 100 at a time. For each one matched by email address, the Core API consent route is called with email consent set to the list's status | `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L108-L202`, `glofox/packages/notifier-pusher/src/Infra/Http/MemberConsentHttpClient.ts:L14-L29` |

Other facts:

| Fact | Evidence |
|---|---|
| How "subscribed" is decided when Glofox writes to the list: the member's email consent flag if it is set, otherwise the older marketing flag | `glofox/packages/notifier-pusher/src/Domain/User/User.ts:L12-L20` |
| The list credentials live on the location record in the Core database | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L62-L67` |
| The handlers of this runtime | `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L706-L752` |
| The webhook route is published in production and goes to the Core API | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L980-L983` |
| No publisher of the "sync users" action was found | Keyword search for the action name in all analysed application repositories: only the consumer above. The bulk path may be unused, or started by a tool that is not in these repositories |

**How the webhook call is authenticated.** For a list that has a stored signing secret, the Core API requires a signature header: an HMAC-SHA256 over a timestamp and the raw body, accepted within 300 seconds (`api/app/Glofox/Domain/Webhooks/Http/Requests/MailchimpWebhookRequest.php:L64-L81`, `api/app/Glofox/Domain/Webhooks/Services/MailchimpWebhookSignatureVerifier.php:L13-L50`). For a list without one, it accepts a shared secret in the query string of the address, compared with a value from the environment; a code comment says this form is kept until a rollout completes (`api/app/Glofox/Domain/Webhooks/Http/Requests/MailchimpWebhookRequest.php:L34-L62`). On the sending side, the address registered at the provider still carries that query-string secret unless a feature flag is on for the location (`glofox/packages/notifier-pusher/src/Domain/Task/MailchimpWebhookCreate.ts:L97-L109`). A GET is always accepted, because the provider checks the address that way, and it changes nothing (`api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L29-L32`).

Both consent writes go through the Core API consent service. They therefore follow the Core API rules described in [07](07-consent-management-deep-dive.md), not the `communications` rules. A failed list write or a failed bulk sync is logged as a warning and not retried (`glofox/packages/notifier-pusher/src/Domain/Task/MailchimpUserCreate.ts:L76-L77`, `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L196-L197`). No code in the analysed repositories sends a campaign or any email through the mailing-list provider; the calls found are list members and list webhooks only (keyword search in the Core API and in `notifier-pusher`).

## F. What partners receive

| Flow | What is sent | Evidence |
|---|---|---|
| GymSales member sync | For eleven member and membership event types, and for `CONSENT_UPDATED`, the whole member record is posted to GymSales with an HMAC signature, when a GymSales integrator exists for the location's namespace | `glofox/packages/notifier-pusher/src/Domain/Task/GymSalesUserNotify.ts:L55-L121`, `glofox/packages/notifier-pusher/src/Infra/Http/GymSalesHttpClient.ts:L17-L40`, `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L658-L662` |
| Generic partner webhooks | Any partner in the `integrators` collection receives the event types it subscribed to. The types the code can forward include `CONSENT_UPDATED` and `MOBILE_NOTIFICATION_INITIATED` | `glofox/packages/notifier-pusher/src/Domain/Task/TriageV2GenericWebhookForwarder.ts:L75-L94`, `glofox/packages/notifier-pusher/src/Domain/Task/TriageV2GenericWebhookForwarder.ts:L244-L264` |
| Push event | `MOBILE_NOTIFICATION_INITIATED` is in the list of events that get only the generic webhook task. No task sends a push | `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L820-L833`, `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L184-L193` |

The GymSales member sync is separate from WhatsApp. WhatsApp messages do not depend on it; see [28](28-gymsales-side-of-whatsapp.md).

## G. Observations

Facts with their evidence. Whether each is acceptable is a decision for the owners.

| # | Observation | Evidence |
|---|---|---|
| G1 | An internal `communications` route returns each location's Twilio auth token to any caller that holds the shared API key. `notifier-pusher` is one such caller | `communications/cmd/communications/internal/usecases/messageconfiguration/res.go:L11-L16`, `glofox/packages/notifier-pusher/src/Infra/Http/CommunicationsHttpClient.ts:L14-L28` |
| G2 | The triage runtime writes each event it re-publishes to its log at information level. Only consent content is removed. For an SMS event that means phone numbers and message text. The production log level is information | `glofox/packages/notifier-pusher/src/Domain/Publisher/TriageEventPublisher.ts:L13-L35`, `glofox/.circleci/deployment-config/notifier-pusher-triage/platform.tfvars:L28` |
| G3 | The Twilio task logs the provider's response object, and the GymSales task logs the whole member record it sends | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L77`, `glofox/packages/notifier-pusher/src/Domain/Task/GymSalesUserNotify.ts:L101-L106` |
| G4 | The mailing-list sync writes member email addresses to the log | `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L180-L182` |
| G5 | A failed Twilio call on this path is reported to Horus and not retried. If the report to Horus also fails, the task throws and the whole event is redelivered, which can send the message again to every recipient | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L78-L84` |
| G6 | The SMS sender on this path performs no consent check of its own. A change of consent between the Horus check and the send is not seen | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L28-L89` |
| G7 | The path depends on a Twilio product with an announced end date | Section D.3 (external source) |
| G8 | A mailing-list provider's status can overwrite a member's email consent in Glofox, in both directions: an unsubscribe there switches email consent off, and a subscribe there switches it on | Section E, `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L60-L73` |
| G10 | The webhook is created with the provider's "api" source switched on, so changes that Glofox itself makes through the provider's interface may come back as webhook events. Together with the fall-back to the older marketing flag when Glofox writes "subscribed", that could turn the older flag into an explicit email consent. This depends on provider behaviour and was not tested | `glofox/packages/notifier-pusher/src/Infra/Http/MailchimpWebhookHttpClient.ts:L21-L36`, `glofox/packages/notifier-pusher/src/Domain/User/User.ts:L12-L20` |
| G11 | Unless a feature flag is on for the location, the webhook address registered at the provider carries a shared secret in its query string, and the Core API accepts that secret for any list without a stored signing secret | `glofox/packages/notifier-pusher/src/Domain/Task/MailchimpWebhookCreate.ts:L97-L109`, `api/app/Glofox/Domain/Webhooks/Http/Requests/MailchimpWebhookRequest.php:L51-L62` |
| G9 | The SMS event is published three times by triage, each copy with phone numbers and text, and the triage topic is among the archived topics in production | Section C, `gf-app-infra/modules.tf:L616-L624` |

G5 and G10 were read from control flow and were not exercised.

## H. What was not read or not found

| Item | Status |
|---|---|
| The booking-partner runtime and the two brand runtimes | Not read; outside messaging. One exception, read in the second pass of 18 December: the task that confirms a booking to the partner passes the online class link ([32](32-video-deep-dive.md), section B.1) |
| The Intercom tasks | Read in the second pass of 18 December. Staff and location records only ([30](30-chat-deep-dive.md), section B.2) |
| The `notifier-webhooks`, `auth`, `booking` and `booking-api` packages of the same repository | Not read, except the files in `auth` cited in [27](27-users-auth-and-audience-services.md) |
| Contents of the `integrators` collection: which partners exist and which events they subscribed to | Runtime data; not inspected by design |
| Whether the Horus path carries traffic | Not derivable from code |
| The "Glofox automated message" runtime | NOT FOUND in the code at the analysed commit |

## I. Key files

| # | File | Symbol | What to read it for |
|---|---|---|---|
| 1 | `glofox/packages/notifier-pusher/src/services.ts:L43-L111` | `services` | Which runtimes exist and what each loads |
| 2 | `glofox/packages/notifier-pusher/src/Domain/Handler/AbstractEventHandler.ts:L30-L103` | `handle`, `handleEvent` | Task execution, task cache, failure behaviour |
| 3 | `glofox/packages/notifier-pusher/src/Domain/Task/TriageIntegrationForwarder.ts:L29-L61` | `execute` | Fan-out to integration queues |
| 4 | `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L28-L89` | `execute` | The SMS send |
| 5 | `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L108-L202` | `syncMailchimpUsers` | Consent written from the mailing list |
| 6 | `glofox/packages/notifier-pusher/adr/0002_triage-and-consumers.md:L16-L30` | Decision record | Why triage and consumers are split |
