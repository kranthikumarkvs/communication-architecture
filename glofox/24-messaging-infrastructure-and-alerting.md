# 24 — Messaging infrastructure and alerting

*Added on 18 December 2026 from two repositories that were not part of the first analysis: `gf-app-infra` (topics, queues, databases, buckets) and `gf-cloudwatch-alarms` (alarms and where they are sent).*

Confidence for this document: CONFIRMED for what the Terraform files define. Terraform is a definition, not observed state: nothing here was compared with the running cloud account. Evidence type is "Infrastructure definition" throughout unless a row says otherwise.

## A. What this document settles

The first version of this package could say what the services do with a queue message but not how the queues are built. Those definitions are now read. In short:

1. **A failing command is tried twice, then parked.** Every `communications` queue has a dead-letter queue and a maximum receive count of two.
2. **A command that nobody consumes is deleted after one day.** A parked command is kept for 14 days.
3. **The high-priority email queue exists in production**, with a subscription filter on a message attribute.
4. **Production keeps a copy of every message published to the command topics**, by sending it to a delivery stream that forwards to an HTTP endpoint.
5. **Six of the nine `communications` queues have alarms.** The WhatsApp queue, the email-to-address queue and the new-member queue have none, and neither do their dead-letter queues.
6. **Queue alarms for `communications` are created in production only.**

Sections C to H give the definitions. Section I lists observations for the IPS discussion.

## B. Where the definitions live

| Repository | Content | Environments | Evidence |
|---|---|---|---|
| `gf-app-infra` | One root module with 192 module blocks: topics, queues, databases, buckets, service discovery | 14 variable files: `platform`, `staging`, `development`, `feature` and ten named sandboxes | `gf-app-infra/modules.tf:L2235-L2372`, `gf-app-infra/configs/platform.tfvars:L112-L142` |
| `gf-cloudwatch-alarms` | 145 module blocks: alarm topics, a Slack notifier, service, queue and database alarms | `platform`, `staging`, `development` | `gf-cloudwatch-alarms/modules.tf:L51-L225`, `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/platform.tfvars:L29-L51` |

The environment called `platform`, short name `plat`, is production. That reading comes from the repository's own guidance file and from the production host names in `gf-app-infra/configs/platform.tfvars:L16`; the host names are not reproduced here.

Three modules used by these files are fetched from other repositories and were not analysed: the topic module, the alarm module and the Slack notifier module (`gf-app-infra/modules.tf:L2364-L2365`, `gf-cloudwatch-alarms/modules/sqs-alarms/main.tf:L4-L5`, `gf-cloudwatch-alarms/modules.tf:L197-L198`). Where a behaviour depends on them, the text says so.

## C. How every queue is built

All queues in this document come from one local module.

| Property | Value | Evidence |
|---|---|---|
| Queue name | `<name>-<environment>` | `gf-app-infra/modules/sqs/main.tf:L16-L19` |
| Dead-letter queue | One per module call, named `glofox-<name>-deadletter-<environment>` | `gf-app-infra/modules/sqs/main.tf:L4-L7` |
| Maximum receive count | 2 unless the caller sets another value | `gf-app-infra/modules/sqs/variables.tf:L47-L51`, `gf-app-infra/modules/sqs/main.tf:L23` |
| Visibility timeout | 30 seconds unless the caller sets another value | `gf-app-infra/modules/sqs/variables.tf:L53-L57` |
| Retention on the queue | 86,400 seconds (one day) unless the caller sets another value | `gf-app-infra/modules/sqs/variables.tf:L59-L63` |
| Retention on the dead-letter queue | 1,209,600 seconds (14 days), fixed | `gf-app-infra/modules/sqs/main.tf:L8` |
| Long polling | 20 seconds on both queues | `gf-app-infra/modules/sqs/main.tf:L9`, `gf-app-infra/modules/sqs/main.tf:L21` |
| Who may send to the queue | Any principal, on condition that the source is one of the listed topics | `gf-app-infra/modules/sqs/gf-event-queue-policy.json.tpl:L4-L16`, `gf-app-infra/modules/sqs/main.tf:L59-L65` |
| Topic subscription | One per topic and queue, with a filter policy on a message attribute | `gf-app-infra/modules/sqs/main.tf:L68-L77` |
| Encryption setting | None set in the module | `gf-app-infra/modules/sqs/main.tf:L16-L28` |

The module sets no encryption attribute. Whether the queues are encrypted then depends on provider and account defaults, which are not in the repositories. This document draws no conclusion from the absence.

## D. `communications` topics and queues

None of these module calls sets a receive count, a visibility timeout or a retention period, so the defaults in section C apply to all nine: two receives, 30 seconds, one day. The 30 seconds is only the queue's default; the `communications` consumers ask for 120 seconds on every receive (`communications/cmd/communications/internal/queue/consumer.go:L14-L15`).

| Queue | Accepts events | From topic | Evidence |
|---|---|---|---|
| `communications-send-email` | `SendEmailV1`, `SEND_EMAIL_FROM_TEMPLATE` | `communications-commands` | `gf-app-infra/modules.tf:L2258-L2272` |
| `communications-send-email-priority` | The same two events, only when the attribute `message_group` is `high-priority` | `communications-commands` | `gf-app-infra/modules.tf:L2274-L2284` |
| `communications-send-email-to-address` | `SEND_EMAIL_TO_ADDRESS` | `communications-commands` | `gf-app-infra/modules.tf:L2338-L2349` |
| `communications-send-sms` | `SendSMSV1` | `communications-commands` | `gf-app-infra/modules.tf:L2299-L2310` |
| `communications-send-push` | `SEND_PUSH` | `communications-commands` | `gf-app-infra/modules.tf:L2312-L2323` |
| `communications-send-whatsapp` | `SEND_WHATSAPP` | `communications-commands` | `gf-app-infra/modules.tf:L2325-L2336` |
| `communications-update-location-consent` | `PERFORM_LOCATION_CONSENT_UPDATE` | `communications-commands` | `gf-app-infra/modules.tf:L2286-L2297` |
| `communications-webhooks` | `CommunicationsWebhookEventV1` | `communications-webhooks` | `gf-app-infra/modules.tf:L2235-L2256` |
| `communications-new-member-added` | `NEW_MEMBER_ADDED` | The general application events topic | `gf-app-infra/modules.tf:L2351-L2362` |

The two topics are created by the external topic module (`gf-app-infra/modules.tf:L2248-L2256`, `gf-app-infra/modules.tf:L2364-L2372`). Their access policy, meaning who may publish a command, is inside that module and was **not found in the analysed repositories**. The services' own deployment files list the topics each service may publish to; see [14](14-security-and-compliance.md).

### D.1 What two receives means

The consumer library deletes a message only after the handler succeeds. After a failure it sets the message's visibility timeout to a value chosen by the service (`communications/vendor/github.com/glofoxinc/message-libs-go/sqs/driver_v1.go:L181-L199`). `communications` sets that value to 120 seconds for its send consumers, the same as its normal visibility timeout (`communications/cmd/communications/internal/queue/consumer.go:L14-L15`, `communications/cmd/communications/internal/queue/smsconsumer.go:L66`). So the second attempt comes about two minutes after the first. Put together with the queue definition:

```mermaid
flowchart TB
    P["Command published"] --> Q[["Queue<br/>kept one day"]]
    Q --> R1["First receive"]
    R1 -->|"handler succeeds"| DEL["Deleted"]
    R1 -->|"handler fails"| R2["Second receive<br/>about two minutes later"]
    R2 -->|"handler succeeds"| DEL
    R2 -->|"handler fails"| DLQ[["Dead-letter queue<br/>kept 14 days"]]
    Q -->|"not consumed for one day"| GONE["Deleted by the queue<br/>not moved to the dead-letter queue"]
    DLQ --> AL{"Alarm defined<br/>for this queue?"}
    AL -->|"yes, six queues"| SL["Alarm topic"]
    AL -->|"no, three queues"| NONE["Nothing in the alarm repository"]
```

This replaces the earlier statement in [12](12-reliability-and-error-handling.md) that the redrive policy was unknown. It also bounds the duplicate risk described there: a send that succeeded at the provider but failed afterwards can be repeated once, not indefinitely.

No code that reads a `communications` dead-letter queue, and no redrive tool for one, was found in `communications` or in the two infrastructure repositories. The dead-letter triage tool described in [23](23-automations-send-decisions.md) belongs to `automations`.

### D.2 The high-priority email queue

| Fact | Evidence |
|---|---|
| The queue and the two filter policies exist only when a flag is true. The flag is false by default | `gf-app-infra/variables.tf:L1602-L1606`, `gf-app-infra/modules.tf:L2274-L2284` |
| The flag is true in production and in the development environment | `gf-app-infra/configs/platform.tfvars:L142`, `gf-app-infra/configs/development.tfvars:L60` |
| It is not set in any other variable file, staging included, so those environments have one email queue | Search for the flag name across `gf-app-infra/configs`: two hits |
| With the flag on, the normal queue accepts the two email events only when the attribute is absent or has another value | `gf-app-infra/modules.tf:L2265-L2267` |
| The service that sets the attribute is `auth-v2`, for sign-in and verification codes | `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L39-L42` |

The publisher is described in [27](27-users-auth-and-audience-services.md). This closes gap §6 in [17](17-unknowns-and-gaps.md).

## E. Other queues that carry communication traffic

### E.1 `automations`

Ten queues. All use the default of two receives. The visibility timeouts are set per queue.

| Queue | Visibility timeout | Fed by | Evidence |
|---|---|---|---|
| `automations-triggers` | 300 s | Written directly by the service | `gf-app-infra/modules.tf:L1518-L1527` |
| `automations-member-loyalty-by-time` | 300 s | Written directly | `gf-app-infra/modules.tf:L1529-L1539` |
| `automations-actions` | 120 s | Written directly | `gf-app-infra/modules.tf:L1541-L1550` |
| `automations-campaign-actions` | 120 s | Written directly | `gf-app-infra/modules.tf:L1552-L1561` |
| `automations-campaign-messages` | 600 s | Written directly | `gf-app-infra/modules.tf:L1563-L1572` |
| `automations-new-service-started` | 300 s | Written directly | `gf-app-infra/modules.tf:L1574-L1583` |
| `automations-enterprise-campaigns` | 300 s | Written directly | `gf-app-infra/modules.tf:L1585-L1594` |
| `automations-instant-actions` | 120 s | `automations-commands` topic, two cancellation-request events | `gf-app-infra/modules.tf:L1596-L1609` |
| `automations-execute-catalogue-workflow` | 120 s | `automations-commands` topic, one event | `gf-app-infra/modules.tf:L1611-L1624` |
| `automations-event-triggers` | 120 s | Three topics; events `MemberJourneyStageChangedV1`, `InitialRetriablePaymentFailedV1`, `MEMBER_TRANSFER_COMPLETE` | `gf-app-infra/modules.tf:L1636-L1649` |

The three event names on the last row are the same three that [23](23-automations-send-decisions.md) found in the service code. A comment in an `automations` local script had said that a deployed queue has a dead-letter queue with a receive count of two; the definition confirms it for all ten.

The service configuration of `automations` names nine queues (`automations/src/main/resources/application.properties:L94-L102`). The tenth here, `automations-execute-catalogue-workflow`, has no counterpart there, and a keyword search of the `automations` repository at the analysed commit finds no reference to it. What consumes it is unknown.

### E.2 `notifier-pusher`, push and users

| Queue | Receives | Maximum receives | Evidence |
|---|---|---|---|
| `notifier-pusher` | 58 event names from eight topics, among them `SMS_TRIGGERED`, `CONSENT_UPDATED`, `NEW_MEMBER_ADDED` and `MOBILE_NOTIFICATION_INITIATED` | 3 | `gf-app-infra/modules.tf:L641-L654` |
| Eleven queues fed by the `notifier-pusher-triage` topic, one of them `notifier-pusher-integrations-twilio` with the filter value `TWILIO` | Events re-published by the triage step | 3 | `gf-app-infra/modules.tf:L657-L691` |
| `push_notifications` | `MOBILE_NOTIFICATION_INITIATED` | 2 | `gf-app-infra/modules.tf:L1349-L1363` |
| `users-standard` | `REGISTERED_DEVICES_UPDATED` and four other events, from four topics | 2 (default) | `gf-app-infra/modules.tf:L1375-L1386` |
| `crm-integrations-consent` | `CONSENT_UPDATED` | 3 | `gf-app-infra/modules.tf:L2414-L2427` |

`MOBILE_NOTIFICATION_INITIATED` is delivered to two queues: `push_notifications` and `notifier-pusher`. The first sends the push. The second only forwards the event to partner webhooks; see [26](26-notifier-pusher-and-horus-sms.md). That answers the question in gap §1 about a second push consumer.

The consumer of `crm-integrations-consent` is a service that is not in the analysed repositories.

### E.3 Agreements, online classes and CRM integrations

*Added in the second pass of 18 December 2026. These queues carry no message to a member themselves, but each sits on a path that ends in one or holds member data. The flows are in [32](32-video-deep-dive.md) and [33](33-forms-deep-dive.md).*

| Queue | Receives | Maximum receives | Alarms found | Evidence |
|---|---|---|---|---|
| `electronic-agreements` | Five event names from three topics: a document provider webhook, membership bought, new member added, membership expired, membership cancelled | 2 | Age and depth of the queue; any message in its dead-letter queue | `gf-app-infra/modules.tf:L959-L975`, `gf-cloudwatch-alarms/modules.tf:L2159-L2184` |
| `electronic-agreements-webhook` | One event name from its own topic | 1, the default of its variable; no environment file overrides it | Age and depth of the queue; any message in its dead-letter queue | `gf-app-infra/modules.tf:L977-L1000`, `gf-app-infra/variables.tf:L614-L638`, `gf-cloudwatch-alarms/modules.tf:L2186-L2211` |
| `live-class-link` | Ten class and booking event names from three topics | 3 | None found | `gf-app-infra/modules.tf:L892-L905` |
| `member-journey` | New member added, and an acknowledgement of a lead campaign merge | 2 (default) | Age of the oldest message; any message in its dead-letter queue | `gf-app-infra/modules.tf:L582-L594`, `gf-cloudwatch-alarms/modules.tf:L2235-L2259` |
| `crm-integrations`, `crm-integrations-membership`, `crm-integrations-visits` | One topic each, no filter | 2 (default) | None found for the queues; one log alarm on the service | `gf-app-infra/modules.tf:L2374-L2412`, `gf-app-infra/modules.tf:L2429-L2447`, `gf-cloudwatch-alarms/modules.tf:L2216-L2230` |
| `ghl` | Its own topic, no filter | 2 (default) | None found | `gf-app-infra/modules.tf:L3257-L3276` |

Three things stand out. In production the agreements queues keep an unconsumed message for seven days, where the default for the queues in this document is one day (`gf-app-infra/variables.tf:L664-L667`, `gf-app-infra/configs/platform.tfvars:L62`; default in section C). A webhook event forwarded to the agreements webhook queue gets a single attempt. And the agreements function has its own alarms for latency, errors and error responses (`gf-cloudwatch-alarms/modules.tf:L2098-L2157`), while the live class link function and queue have none. The live class link topic and queue are switched off in eight of the named test environments (for example `gf-app-infra/configs/bartik.tfvars:L34-L35`).

The consumers of `live-class-link`, `member-journey`, the three `crm-integrations` queues and `ghl` are not in the analysed repositories. The consumer of `electronic-agreements` is the agreements service in `gopkg`.

## F. Message archive on the topics

| Fact | Evidence |
|---|---|
| A delivery stream named `sns-archival-lambda` is created when one flag is true. The flag is false by default and true in production | `gf-app-infra/modules.tf:L450-L462`, `gf-app-infra/variables.tf:L1344-L1348`, `gf-app-infra/configs/platform.tfvars:L112` |
| The stream forwards to an HTTP endpoint with an access key read from the parameter store. Buffering is 5 MB or 300 seconds | `gf-app-infra/modules/kinesis-firehose/main.tf:L71-L82` |
| Only records that fail delivery are written to a storage bucket. Public access to that bucket is blocked. No expiry rule is set on it | `gf-app-infra/modules/kinesis-firehose/main.tf:L55-L68`, `gf-app-infra/modules/kinesis-firehose/main.tf:L83-L89` |
| The topic module is told to create a delivery-stream subscription on 45 topics, among them `communications-commands`, `communications-webhooks`, `automations-commands`, the `notifier-pusher` topic and the device-registration topic | `gf-app-infra/modules.tf:L2370-L2371`, `gf-app-infra/modules.tf:L2254-L2255`, `gf-app-infra/modules.tf:L1632-L1633`, `gf-app-infra/modules.tf:L612-L613`, `gf-app-infra/modules.tf:L1371-L1372` |
| A second variable describes a database hook for the archive. It is declared and marked unused | `gf-app-infra/variables.tf:L1350-L1355` |

Confidence: PARTIALLY VERIFIED. The subscription itself is made inside the external topic module, so its exact form (raw delivery, any filter) was not read. What the receiving endpoint does with a message, where it stores it and for how long are **not found in the analysed repositories**.

Why it matters: command payloads contain message bodies, and some contain one-time codes or a password-reset link (see [27](27-users-auth-and-audience-services.md)). If the subscription works as its name says, a copy of each leaves the queueing system for a store whose retention is unknown.

## G. Databases, buckets and registered services

| Resource | Definition | Evidence |
|---|---|---|
| Communications reporting database | Managed MySQL, storage encryption on, not publicly accessible, private subnets, master password read from the parameter store | `gf-app-infra/modules.tf:L2017-L2073` |
| The same, production values | Two availability zones, deletion protection, a read replica, seven days of backups, 500 GB | `gf-app-infra/configs/platform.tfvars:L132-L140` |
| An `Owner` tag on that database | Value `amplify`. This is a tag, not a team assignment; `CODEOWNERS` in `communications` names `@glofoxinc/connect` | `gf-app-infra/modules.tf:L2056-L2059` |
| Bucket `communications-service` | Objects expire after seven days | `gf-app-infra/modules.tf:L2710-L2718`, `gf-app-infra/modules/s3/main.tf:L41-L51` |
| What `communications` keeps in that bucket | Email attachments | `communications/cmd/communications/internal/attachment/client.go:L25-L50`, `communications/.circleci/deployment-config/communications/platform.tfvars:L63` |
| Bucket `automations-archive` | Created in production; no expiry set in the call | `gf-app-infra/modules.tf:L2826-L2835`, `gf-app-infra/configs/platform.tfvars:L156` |
| Member-aggregate database | Production values: two availability zones, deletion protection, replica, seven days of backups, 400 GB | `gf-app-infra/configs/platform.tfvars:L164-L172` |
| Horus | Its own load-balancer listener and host name | `gf-app-infra/modules.tf:L132-L150` |

The seven-day expiry on the attachment bucket is the first retention rule found at infrastructure level. The MongoDB clusters that hold the Core and Communications databases are **not defined in these repositories**, so their encryption, backups and retention remain unknown (gap §10, gap §14).

**Registered services.** One list names every private service. The entries relevant here: `communications`, `communications-consumer`, `communications-consent-consumer`, `communications-reports`, `push-notifications`, `automations`, `action-scheduler`, `trigger-scheduler`, `member-aggregate`, `audiences`, `users`, `users-standard-consumer`, `auth-v2`, `notifier-pusher` with its triage, default and integration runtimes, `bulk-updates` and `php-parity` (`gf-app-infra/variables.tf:L1200-L1341`). The comment above the list says entries are never removed, so presence in the list does not prove a service is still running (`gf-app-infra/variables.tf:L1197-L1199`).

## H. Alarms

### H.1 Where an alarm goes

```mermaid
flowchart LR
    AL["CloudWatch alarm"] --> T1(["cloudwatch-alarms-communications"])
    AL --> T2(["cloudwatch-alarms-sms"])
    AL --> T3(["cloudwatch-alarms-users-squad"])
    AL --> T4(["cloudwatch-alarms-automations"])
    AL --> T5(["cloudwatch-alarms-platform-squad"])
    AL --> PD(["Pager topic"])
    T1 --> L["Slack notifier function"]
    T2 --> L
    T3 --> L
    T4 --> L
    T5 --> L
    L --> S["Slack channel chosen from a topic-to-webhook map"]
```

| Fact | Evidence |
|---|---|
| 18 alarm topics, one per squad or subject | `gf-cloudwatch-alarms/modules.tf:L51-L193` |
| One notifier function is subscribed to all of them and picks a Slack webhook from a map | `gf-cloudwatch-alarms/modules.tf:L197-L225` |
| A separate pager topic is used by the alarms marked for on-call | `gf-cloudwatch-alarms/modules.tf:L43-L47` |
| The map's comments name the channels: communications alerts, SMS alerts, users squad alerts, automations alerts | `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/platform.tfvars:L9-L27` |

### H.2 Service alarms

| Service | Alarms | Sent to | Evidence |
|---|---|---|---|
| `communications-service` | No running task; CPU at or above 80; memory at or above 80; one or more log lines at level `panic` | Communications and SMS topics | `gf-cloudwatch-alarms/modules.tf:L887-L906` |
| `communications-reports-service` | The same four | Communications topic | `gf-cloudwatch-alarms/modules.tf:L908-L923` |
| `push-notifications-service` | The same four, with two panic lines in 60 seconds | Platform squad and communications topics | `gf-cloudwatch-alarms/modules.tf:L1238-L1255` |
| `automations-service`, `action-scheduler-service`, `trigger-scheduler-service` | No running task; CPU and memory at 80; an out-of-memory log line in 60 seconds | Automations topics | `gf-cloudwatch-alarms/modules.tf:L1406-L1454` |
| Communications database | No running instance or less than 5 GB free: pager topic. Less than 10 GB free: an information topic | Pager and information topics | `gf-cloudwatch-alarms/modules.tf:L310-L323`, `gf-cloudwatch-alarms/modules/rds-alarms/main.tf:L4-L25` |

How the four service alarms are built: `gf-cloudwatch-alarms/modules/fargate-alarms/main.tf:L11-L122`. The log pattern is `gf-cloudwatch-alarms/modules.tf:L44`.

### H.3 Queue alarms

"Oldest message" means the age of the oldest message waiting, in seconds. Every dead-letter alarm fires at one visible message.

| Queue | Oldest-message alarm | Dead-letter alarm | Sent to | Evidence |
|---|---|---|---|---|
| `communications-send-email` | 900 s, and a second alarm at 480 s | Yes | Communications topic; the 480 s alarm goes to the users squad topic | `gf-cloudwatch-alarms/modules.tf:L998-L1035` |
| `communications-send-email-priority` | 180 s | Yes | Communications topic | `gf-cloudwatch-alarms/modules.tf:L1063-L1087` |
| `communications-send-sms` | 900 s | Yes | SMS topic | `gf-cloudwatch-alarms/modules.tf:L1089-L1113` |
| `communications-send-push` | 900 s | Yes | Communications topic | `gf-cloudwatch-alarms/modules.tf:L1037-L1061` |
| `communications-webhooks` | 1,800 s | Yes | Communications topic | `gf-cloudwatch-alarms/modules.tf:L972-L996` |
| `communications-update-location-consent` | 900 s | Yes | Communications topic | `gf-cloudwatch-alarms/modules.tf:L1115-L1139` |
| `communications-send-whatsapp` | **None** | **None** | | See below |
| `communications-send-email-to-address` | **None** | **None** | | See below |
| `communications-new-member-added` | **None** | **None** | | See below |
| `push_notifications` | 3,600 s; also 1,000 waiting, 2,000 sent and 40 empty receives, each per minute according to the alarm descriptions | Yes | Platform squad and communications topics | `gf-cloudwatch-alarms/modules.tf:L1203-L1236` |
| Ten `automations` queues | 300 s, 420 s or 720 s depending on the queue | Yes, all ten | Automations topic | `gf-cloudwatch-alarms/modules.tf:L1458-L1827` |
| `notifier-pusher` and its triaged queues, including the Twilio one | 600 s; four of them also page at 1,800 s | **None** | Platform squad topic | `gf-cloudwatch-alarms/modules.tf:L1831-L2077` |

The three "None" rows rest on a keyword search of every `.tf` and `.tfvars` file in `gf-cloudwatch-alarms` for `whatsapp`, `send-email-to-address`, `new-member-added` and `gymsales`: no hits. The dead-letter alarms defined in the repository were listed by queue name (31 in total); none belongs to `notifier-pusher`, `users-standard` or `crm-integrations-consent`. No alarm was found for the `horus`, `users`, `member-aggregate` or `auth-v2` services. "Not found" here means not found in this repository; another monitoring tool may watch them.

The five kinds of queue alarm and their metrics: `gf-cloudwatch-alarms/modules/sqs-alarms/main.tf:L4-L120`. The evaluation period comes from the external alarm module and was not read.

### H.4 Which environments get the alarms

| Alarm group | Controlled by | Production | Staging and development | Evidence |
|---|---|---|---|---|
| `communications` queue alarms | `communications_queue_alert_create`, default false | true | not set | `gf-cloudwatch-alarms/variables.tf:L133-L137`, `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/platform.tfvars:L42` |
| `automations` queue alarms | `automations_queue_alert_create`, default false | true | not set | `gf-cloudwatch-alarms/variables.tf:L109-L113`, `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/platform.tfvars:L37` |
| Push and `notifier-pusher` alarms | `platform_squad_alert_create` | true | false | `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/platform.tfvars:L32`, `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/staging.tfvars:L29` |
| Pager alarms | `sre_pd_create`, default false | true | not set | `gf-cloudwatch-alarms/variables.tf:L49-L53`, `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/platform.tfvars:L31` |
| `communications` service alarms | No flag | created | created | `gf-cloudwatch-alarms/modules.tf:L887-L906` |

## I. Observations

Facts with their evidence. Whether each is acceptable is a decision for the owners.

| # | Observation | Evidence |
|---|---|---|
| I1 | A command gets two attempts about two minutes apart. A provider outage that lasts longer than that sends every affected command to the dead-letter queue, where nothing in the analysed code re-drives it | `gf-app-infra/modules/sqs/variables.tf:L47-L51`, `communications/cmd/communications/internal/queue/consumer.go:L14-L15` |
| I2 | The queues keep a message for one day. If consumers are stopped for longer, the commands are deleted and never reach the dead-letter queue | `gf-app-infra/modules/sqs/variables.tf:L59-L63` |
| I3 | A WhatsApp command, an email-to-address command or a new-member event that fails twice is parked without any alarm defined in the alarm repository | Section H.3 |
| I4 | The only log-based alarm on the `communications` service matches level `panic`. No alarm in this repository is built on error-level log lines, provider error rates or delivery outcomes | `gf-cloudwatch-alarms/modules.tf:L44`, `gf-cloudwatch-alarms/modules.tf:L896-L897` |
| I5 | No `communications` queue alarm uses the pager topic. They go to the Slack notifier | `gf-cloudwatch-alarms/modules.tf:L972-L1139` |
| I6 | Staging has no high-priority email queue, so the priority path cannot be exercised there as it runs in production | Section D.2 |
| I7 | Production archives the command topics to an external endpoint with unknown retention | Section F |
| I8 | The alarm repository's variable files hold the Slack webhook addresses in plain text. They are not reproduced here | `gf-cloudwatch-alarms/configs/eu-west-1/gf-cloudwatch-alarms/platform.tfvars:L7-L27` |
| I9 | A queue accepts a message from any principal as long as the source is one of its topics. Who may publish to those topics is not in the analysed repositories | `gf-app-infra/modules/sqs/gf-event-queue-policy.json.tpl:L4-L16` |

## J. What was not read or not found

| Item | Status |
|---|---|
| The external topic, alarm and Slack notifier modules | Not in the analysed repositories |
| Container definitions, task roles and network rules of the services | Not in `gf-app-infra`. Each service's own deployment files carry its container count and the topics and queues it may use |
| MongoDB cluster definitions | NOT FOUND in the analysed repositories |
| Dashboards, on-call rota, runbooks, incident history | NOT FOUND. Gap §11 is narrowed to these items |
| Modules of `gf-app-infra` unrelated to messaging (payments, bookings, imports and others) | Not read |
| The deployed state of anything above | Not inspected by design |

## K. Key files

| # | File | What to read it for |
|---|---|---|
| 1 | `gf-app-infra/modules/sqs/main.tf:L1-L77` | How every queue, dead-letter queue and subscription is built |
| 2 | `gf-app-infra/modules.tf:L2235-L2372` | The `communications` topics and queues |
| 3 | `gf-app-infra/modules.tf:L1518-L1649` | The `automations` queues |
| 4 | `gf-app-infra/modules.tf:L596-L751` | The `notifier-pusher` topics and queues |
| 5 | `gf-app-infra/configs/platform.tfvars:L105-L172` | Production values |
| 6 | `gf-cloudwatch-alarms/modules.tf:L884-L1139` | `communications` service and queue alarms |
| 7 | `gf-cloudwatch-alarms/modules/sqs-alarms/main.tf:L1-L120` | What each queue alarm measures |
