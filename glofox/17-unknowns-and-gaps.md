# 17 — Unknowns and gaps

Everything that could not be established from the analysed repositories. Each gap answers the same six questions and carries a status. A team is named only where a `CODEOWNERS` file names it; otherwise the row says which repository or kind of owner could clarify, without guessing who that is.

"Not found" in this package always means "not found in the analysed repositories". It is not evidence that the capability does not exist elsewhere.

**Update, 18 December 2026.** Nine more repositories were analysed after the first version: `gf-app-infra`, `gf-cloudwatch-alarms`, `gf-v3-infra`, `gf-routing-infra`, `users`, `auth-v2`, `member-aggregate`, `glofox` (which contains `notifier-pusher`) and, for the WhatsApp path only, `gymsales`. The findings are in documents [24](24-messaging-infrastructure-and-alerting.md) to [28](28-gymsales-side-of-whatsapp.md). Four gaps are closed, ten are narrowed, five are unchanged, and four new ones were opened by what the new repositories showed. Section numbers are unchanged so that older links still work.

**Second update, 18 December 2026.** A second pass that day checked in-app, chat, voice, video and form-related communication ([29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md)). It read the task action of `automations`, which narrows §15, widened §21 with five more services seen by name, and opened four gaps, §24 to §27. The count is now 27 gaps: 4 closed, 11 narrowed and 12 open.

Status values: **CLOSED** means the question asked here is answered from code or definitions. **NARROWED** means part is answered and the rest is stated. **OPEN** means unchanged.

## Summary

| § | Gap | Status | What is still unknown | Impact on an IPS decision |
|---|---|---|---|---|
| 1 | The `notifier-pusher` service | CLOSED | Nothing of the original question | See [26](26-notifier-pusher-and-horus-sms.md) |
| 2 | Which SMS send path is live | NARROWED | The traffic split between two deployed paths | High. The older path uses a provider product with an announced end date |
| 3 | Production queue configuration | CLOSED | Nothing of the original question | See [24](24-messaging-infrastructure-and-alerting.md) |
| 4 | The `users` service | CLOSED | Whether its registration route serves production | See [27](27-users-auth-and-audience-services.md) |
| 5 | GymSales internals | NARROWED | Provider-side settings, pricing, whether status forwarding is switched on | High for WhatsApp |
| 6 | Priority email path | CLOSED | Nothing of the original question | See [27](27-users-auth-and-audience-services.md) |
| 7 | Front ends and gateway routing | NARROWED | Which endpoint each client calls | Medium |
| 8 | Runtime configuration and data | OPEN | Flag values, schema contents, allowances, partner subscriptions | Medium |
| 9 | Volumes, peak load, cost, adoption | OPEN | Every measured number | High for sizing; not derivable from code |
| 10 | Infrastructure definitions | NARROWED | MongoDB clusters, topic access policies, service roles | Medium |
| 11 | Monitoring, alerting, runbooks, incidents | NARROWED | Dashboards, on-call rota, runbooks, incident history | Medium |
| 12 | Ownership and responsibilities | NARROWED | People and the split between engineering, support and onboarding | Medium |
| 13 | Legacy paths still in use | NARROWED | Traffic per route | Medium |
| 14 | Retention, erasure and policy | NARROWED, and wider | Retention of most stores; erasure across five more stores found since | High for compliance work |
| 15 | Parts of `automations` not analysed | NARROWED (second pass) | Next-execution-date calculation, target finders, workflow validators. The task action is now read | Medium |
| 16 | Other Twilio integrations and other products | NARROWED | Whether the six locations now known are the six mentioned in the meeting; other products | Medium |
| 17 | Architecture documents outside the repositories | OPEN | The documents | Low; context only |
| 18 | Provider behaviour that code cannot show | OPEN | Provider console settings | Medium |
| 19 | The `member-aggregate` service | NARROWED | Freshness of its data; see §20 | Medium |
| 20 | The data pipeline behind audiences | OPEN, new | How and how fast member changes reach the audience data | Medium. Decides who is considered for a campaign |
| 21 | Services seen in infrastructure but not analysed | OPEN, new, and wider | `php-parity`, `bulk-updates`, the consumer of consent events for CRM integrations. Added in the second pass: a sign-up service, a GoHighLevel integration, the rest of the external CRM integration, an integrators API | Medium |
| 22 | The topic archive | OPEN, new | What the receiving endpoint stores and for how long | High for compliance work |
| 23 | Shared Terraform modules | OPEN, new | Who may publish to the command topics; alarm evaluation periods | Low to medium |
| 24 | The live class link service | OPEN, new (second pass) | What a member reaches through the join link of an online class, and how the link is checked | Medium. Decides whether video is in scope at all |
| 25 | The task-management service | OPEN, new (second pass) | Who sees a task that an automation creates, and whether anyone is notified | Low to medium |
| 26 | What stands behind an agreement link | OPEN, new (second pass) | The signing page, what the document provider stores, and what protects a link that carries no token | Medium; high for a security review |
| 27 | Who asks for a cancellation-request email | OPEN, new (second pass) | The publisher of the two commands, and the form on which a member writes the reason | Medium. A member-facing flow with legal weight in some countries |

### Gap categories and where they are covered

| Category | Sections |
|---|---|
| Missing repositories | §7, §16, §20, §21, §23, §24, §25, §26 |
| Unresolved service dependencies | §2, §4, §21, §24, §25, §27 |
| Unavailable configurations | §8, §10, §23 |
| External systems not represented in code | §5, §17, §18, §22, §26 |
| Unverified provider behaviour | §5, §18 |
| Unclear tenant-specific behaviour | §8, §13 |
| Missing operational visibility | §9, §11 |
| Incomplete workflow traces | §2, §13, §15, §27, and the table at the end |
| Questions requiring engineering confirmation | Every section ends with one |

---

## §1 The `notifier-pusher` service

| Question | Answer |
|---|---|
| Status | **CLOSED** on 18 December 2026 |
| What was unknown | What `notifier-pusher` does with the events it consumes, which channels it sends on, and whether it calls providers itself. |
| What was found | It forwards events to outside systems: partner webhooks, a mailing-list provider, a support tool for studio staff, GymSales, and Twilio Notify for the Horus SMS path. It sends no email and no push. It does not produce booking confirmations or reminders; those start in the Core API. It consumes the push event only to forward it to partners. Full description in [26](26-notifier-pusher-and-horus-sms.md). |
| Evidence | `glofox/packages/notifier-pusher/src/services.ts:L102-L111`, `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72`, `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L820-L833`. |
| What remains | The contents of the partner list at run time (§8) and whether the SMS runtime still carries traffic (§2). |
| Who could clarify | `@glofoxinc/platform` per `glofox/.github/CODEOWNERS:L7`. |
| Question to ask | "Which integration runtimes of notifier-pusher had messages in the last 30 days?" |

## §2 Which SMS send path is live

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026 |
| What is unknown | The share of SMS traffic on each of the two paths: `communications` (Twilio Programmable Messaging) and Horus plus `notifier-pusher` (Twilio Notify). |
| Why it matters | The two paths differ in consent checks, credit accounting, records and failure behaviour; see the comparison in [26](26-notifier-pusher-and-horus-sms.md), section D.1. The Horus path also depends on a Twilio product with an announced end date of 31 October 2027 (external source, cited in [26](26-notifier-pusher-and-horus-sms.md), section D.3). |
| Evidence found | Both paths are complete in code, deployed and routed. Horus path: `horus/app/src/messages/services/messageService.ts:L77-L113`, `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72`, two containers configured in production (`glofox/.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars:L5-L6`), routes in the production table (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L345-L439`). `automations` uses the `communications` path only: `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/sms/SMSActionExecutor.java:L125-L153`. The meeting transcript says SMS sending was centralised in `communications` this quarter (CONTEXT ONLY). |
| Evidence missing | Front-end code that shows which endpoint the dashboard calls; traffic data. |
| Who could clarify | `@glofoxinc/connect` per `communications/CODEOWNERS:L1-L2`; `@glofoxinc/platform` for the queue of the Twilio runtime. |
| Question to ask | "How many messages did the `notifier-pusher-integrations-twilio` queue receive in the last 30 days, and is there a date to retire that path before Twilio Notify ends?" |

## §3 Production queue configuration

| Question | Answer |
|---|---|
| Status | **CLOSED** on 18 December 2026 |
| What was unknown | For each queue: dead-letter queue, maximum receive count, retention, and subscription filter. |
| What was found | Every queue has a dead-letter queue. `communications` and `automations` queues allow two receives; `notifier-pusher` queues allow three. Messages stay one day on a queue and 14 days on a dead-letter queue. Filters select by event name; the priority email queue filters on a message attribute. Full description in [24](24-messaging-infrastructure-and-alerting.md). |
| Evidence | `gf-app-infra/modules/sqs/main.tf:L4-L28`, `gf-app-infra/modules/sqs/variables.tf:L47-L63`, `gf-app-infra/modules.tf:L2235-L2372`. |
| What remains | Who watches the dead-letter queues that have no alarm, and how a parked command is replayed. No replay tool for `communications` was found. |
| Who could clarify | `@glofoxinc/connect` for the `communications` queues. |
| Question to ask | "What is the procedure when a command lands in a `communications` dead-letter queue, and who watches the WhatsApp, email-to-address and new-member dead-letter queues?" |

## §4 The `users` service

| Question | Answer |
|---|---|
| Status | **CLOSED** on 18 December 2026 for the questions asked; one follow-up remains |
| What was unknown | How device registrations are written to the member record; when `SEND_EMAIL_FROM_TEMPLATE` and `NEW_MEMBER_ADDED` are published. |
| What was found | One device per member, newest registration wins. `NEW_MEMBER_ADDED` is published at registration; the only template command is the password-reset email. Full description in [27](27-users-auth-and-audience-services.md), section B. |
| Evidence | `users/cmd/users/internal/device/service.go:L23-L30`, `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L71-L94`, `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L215-L242`. |
| What remains | The production route table sends the register path to the Core API, and the test table sends it to a backend that is not in the analysed repositories. Whether the registration code in `users` serves production is not determinable (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L500-L503`). |
| Who could clarify | `@glofoxinc/users` per `users/CODEOWNERS:L1-L2`. |
| Question to ask | "Is registration served by the Core API or by the users service in production today, and is storing more than one device per member planned?" |

## §5 GymSales internals

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026 |
| What is unknown | Provider-side settings of the WhatsApp senders; what GymSales charges per message; whether status forwarding to Glofox is switched on for any company; what replaces this path if the product behind it is retired. |
| Why it matters | Every WhatsApp requirement in the IPS template is met, or not met, by another product's code. |
| Evidence found | The provider is Twilio. The 24-hour rule is enforced in GymSales. Template approval is a manual flag. A consent notice is sent before the first message to a new recipient. Message text is stored in GymSales with no clean-up found. Full description in [28](28-gymsales-side-of-whatsapp.md). Key sources: `gymsales/app/workers/external_whatsapp_sender_worker.rb:L65-L96`, `gymsales/app/models/external_whatsapp.rb:L83-L86`, `gymsales/app/models/external_whatsapp.rb:L135-L172`. |
| Evidence missing | Twilio console settings, pricing, the state of the per-company switch, GymSales deployment values. |
| Who could clarify | The GymSales product team. Not identified in the analysed repositories. |
| Question to ask | "Is WhatsApp status forwarding to Glofox enabled for any company, who keeps the template approval flag in step with Twilio, and what is the plan for this integration if GymSales is retired?" |

## §6 Priority email path

| Question | Answer |
|---|---|
| Status | **CLOSED** on 18 December 2026 |
| What was unknown | Whether anything publishes email with the high-priority marker, and whether the priority queue exists in production. |
| What was found | `auth-v2` sets the marker for sign-in codes and verification codes. The queue and its filter exist in production and in the development environment, and the priority consumer is switched on in production. Staging has no priority queue. |
| Evidence | `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L39-L42`, `gf-app-infra/modules.tf:L2274-L2284`, `gf-app-infra/configs/platform.tfvars:L142`, `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L40`. |
| What remains | Password-reset, welcome and booking emails share the normal queue with campaigns. Whether that is intended is a product question. |
| Who could clarify | `@glofoxinc/connect` for the queue; `@glofoxinc/users` for `auth-v2`. |
| Question to ask | "Should password-reset email also use the priority queue?" |

## §7 Front ends and gateway routing

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026 |
| What is unknown | Which API each client calls. For manual SMS, both the Horus route and the `communications` route are routed, so only the front end can tell. |
| Why it matters | It decides which of two implementations is really in use. |
| Evidence found | Route tables and gateway definitions: see [25](25-gateway-routing-and-exposure.md). In production, message-template, consent, register and group-push paths go to the Core API; announcements go to `communications`; the internal prefixes and the unauthenticated status route on `push-notifications` have no route. Neither gateway layer authenticates a user. |
| Evidence missing | Dashboard, member app and Desk front-end code; the web ACL rules; the `php-parity` service. |
| Who could clarify | `@glofoxinc/SRE` per `gf-routing-infra/CODEOWNERS:L1-L2` for routing; the front-end owners for the clients. Not identified. |
| Question to ask | "Which endpoint does the dashboard call to send a manual SMS and to edit message templates?" |

## §8 Runtime configuration and data

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | Feature-flag values per location; the contents of the consent schema documents; which locations are on which schema; WhatsApp allowance records and who creates them; the inbound and status URLs registered on each location's Twilio resources. Added on 18 December 2026: which partners are in the `integrators` collection and which events they subscribed to; which locations have a mailing-list configuration; whether anything still publishes the "sync users" action of the mailing-list link; the state of the GymSales status switch. |
| Why it matters | Several behaviours switch on these values: unsubscribe confirmation, WhatsApp visibility, whether consent history is kept, which webhook receiver is used, and which outside parties receive consent and member events. |
| Evidence found | Flag keys: `communications/pkg/flag/interfaces/flags.go:L8-L15`. Read-only repositories for schemas and allowances: `communications/cmd/communications/internal/repo/consent_schemas/repo.go:L26`, `communications/cmd/communications/internal/repo/message_allowances/repo.go:L29-L39`. A bulk tool exists to rewrite Twilio inbound URLs: `communications/cmd/communications/commands/update-webhook-handler-url/README.md:L1-L10`. Partner selection: `glofox/packages/notifier-pusher/src/Domain/Task/TriageV2GenericWebhookForwarder.ts:L107-L123`. |
| Evidence missing | Database contents and flag-service state. Not inspected by design. |
| Who could clarify | `@glofoxinc/connect` for the communications data; the flag-service owners for flag state; `@glofoxinc/platform` for the partner list. |
| Question to ask | "How many locations use a non-default consent schema? Who provisions `message_allowances`? Do all Twilio messaging services now point at the `communications` inbound URL? Which partners receive `CONSENT_UPDATED`? How many locations have a mailing list connected, and is its bulk sync still used?" |

## §9 Volumes, peak load, cost and adoption

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | Monthly volume per channel, busiest periods, peak rate, growth, delivered-versus-failed ratios, provider spend, number of tenants, WhatsApp adoption. |
| Why it matters | IPS template sections 12 and 13 ask for them, and capacity design depends on them. |
| Evidence found | Only capacity settings: consumer batch size and autoscaling limits (`communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L8-L18`), container counts of the other services (see [26](26-notifier-pusher-and-horus-sms.md) and [27](27-users-auth-and-audience-services.md)), database sizes (`gf-app-infra/configs/platform.tfvars:L132-L140`), and manual metric-gathering scripts that query the tracing platform (`communications/cmd/communications/commands/gather-honeycomb-sms-metrics/README.md:L1-L10`). |
| Evidence missing | Any measured number. Source code and infrastructure definitions contain none. |
| Who could clarify | Whoever runs the metric-gathering scripts and owns the provider accounts. Not identified. |
| Question to ask | "Can you share the latest SMS and communications metrics exports, and the provider usage reports for the last twelve months?" |

## §10 Infrastructure definitions

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026 |
| What is unknown | The MongoDB clusters that hold the Core and Communications databases: encryption, backups, retention, network exposure. The access policy of the command topics, which decides who may publish. Service roles and container definitions. |
| Why it matters | The stored Twilio tokens live in MongoDB. The command topics accept anything their policy allows. |
| Evidence found | Queues, dead-letter queues, the reporting database (encrypted, private, seven days of backups), buckets and service registration: see [24](24-messaging-infrastructure-and-alerting.md). Gateways: see [25](25-gateway-routing-and-exposure.md). Each service's deployment file lists the topics and queues it may use, for example `auth-v2/.circleci/deployment-config/auth-v2/platform.tfvars:L14`. One region appears in these files. |
| Evidence missing | MongoDB definitions; the shared topic module (§23); the modules that turn the services' deployment files into roles. |
| Who could clarify | `@glofoxinc/SRE` per `gf-routing-infra/CODEOWNERS:L1-L2`. No `CODEOWNERS` file was found in `gf-app-infra`, `gf-v3-infra` or `gf-cloudwatch-alarms`. |
| Question to ask | "Where are the MongoDB clusters defined, are they encrypted at rest, and which principals may publish to the communications commands topic?" |

## §11 Monitoring, alerting, runbooks and incidents

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026 |
| What is unknown | Dashboards, on-call rota, runbooks, incident history, service-level objectives, and whether another monitoring tool covers what the alarm repository does not. |
| Why it matters | IPS template sections 9 and 14. |
| Evidence found | Alarm definitions, thresholds and destinations: see [24](24-messaging-infrastructure-and-alerting.md), section H. Six of nine `communications` queues have alarms; three have none. `communications` queue alarms exist in production only and go to Slack topics, not to the pager topic. Signals and Slack alerts emitted by the code: [13](13-observability-and-operations.md). |
| Evidence missing | Monitoring-platform configuration outside the alarm repository and all operational documents. |
| Who could clarify | `@glofoxinc/connect` per `communications/CODEOWNERS:L1-L2`. |
| Question to ask | "Which alerts page someone today for communications, why do three queues have no alarm, and what were the last three incidents?" |

## §12 Ownership and responsibilities

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026 |
| What is unknown | People, and how responsibilities are split between engineering, support and onboarding. |
| Why it matters | IPS template Part A. |
| Evidence found | `@glofoxinc/connect`: `communications` (`communications/CODEOWNERS:L1-L2`), `automations` (`automations/.github/CODEOWNERS:L1`), and the communications, notifications and consent paths of `api` (`api/CODEOWNERS:L79`, `api/CODEOWNERS:L106`, `api/CODEOWNERS:L140-L141`). `@glofoxinc/locations-squad`: dictionaries in `api` (`api/CODEOWNERS:L83`). `@glofoxinc/platform`: `notifier-pusher` (`glofox/.github/CODEOWNERS:L7`). `@glofoxinc/users`: `users`, `auth-v2` and the login package (`users/CODEOWNERS:L1-L2`, `auth-v2/CODEOWNERS:L1-L2`, `glofox/.github/CODEOWNERS:L4`). `@glofoxinc/crm-ops`: `member-aggregate` and `audiences` (`member-aggregate/CODEOWNERS:L1-L2`). `@glofoxinc/SRE`: gateway routing (`gf-routing-infra/CODEOWNERS:L1-L2`). Alarm topics are named per squad (`gf-cloudwatch-alarms/modules.tf:L51-L193`). |
| Evidence missing | No `CODEOWNERS` file was found in `horus`, `gopkg`, `gf-app-infra`, `gf-v3-infra` or `gf-cloudwatch-alarms`. A resource tag on the reporting database names a different owner label than `CODEOWNERS` does (`gf-app-infra/modules.tf:L2056-L2059`); a tag is not a team assignment. Human contacts are not in code. |
| Who could clarify | The organisation chart; not a repository. |
| Question to ask | "Who owns Horus message reports and SMS provisioning in Desk, and who owns the WhatsApp integration on the GymSales side?" |

## §13 Legacy paths still in use

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026 |
| What is unknown | Traffic on each of these: the Core API SMTP fallback, the Core API Twilio webhook, Core API push routes, Horus message routes and status receivers, Desk's own Twilio client, the mailing-list integration. Also what runs the five time-based transactional triggers in the Core API and how its nine notification task classes are used. |
| Why it matters | Each is a second implementation of something `communications` does, with different controls. They decide the real scope of a migration. |
| Evidence found | SMTP fallback: `api/app/Glofox/Domain/Transactional/Sender.php:L91-L101`. Twilio webhook: `api/app/Config/routes/2.2/webhooks.php:L14-L23`. Push routes: `api/app/Config/routes.php:L383-L389`. Horus receivers: `horus/app/src/messages/routes/nonAuthenticated/messageReports.ts:L43-L73`. Desk Twilio client: `gopkg/pkg/clients/sms/sms-setup.go:L84-L200`. Time-based triggers: `api/app/Glofox/Domain/Transactional/Triggers/Provider.php:L19-L28`. Task classes wired in: `api/app/Glofox/GlofoxServiceProvider.php:L1882-L1884`. **New on 18 December 2026:** the production route table still routes the Core API webhook path, the Core API push paths and every Horus message route (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L261-L278`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L345-L439`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L980-L983`). The caller of the Horus route that reports a failed message and refunds credits is `notifier-pusher` (`glofox/packages/notifier-pusher/src/Infra/Http/HorusMessageFailureHttpClient.ts:L14-L32`). The outbound half of the mailing-list integration is in `notifier-pusher` ([26](26-notifier-pusher-and-horus-sms.md), section E). The `api` README describes the monolith as being retired capability by capability (`api/README.md:L22-L26`, Documentation). |
| Evidence missing | Traffic data per route. Routed is not the same as used. Two items in this list were traced on 18 December and are no longer unknown as code: the Core API group-message implementation that production routes to ([05](05-push-notifications-deep-dive.md), section C.4) and the mailing-list link, which is a webhook in the Core API plus tasks in `notifier-pusher` ([26](26-notifier-pusher-and-horus-sms.md), section E). Their traffic is still unknown. |
| Who could clarify | `@glofoxinc/connect` for the `api` communications paths; `@glofoxinc/platform` for `notifier-pusher`. |
| Question to ask | "Which of these legacy paths had traffic in the last 30 days?" |

## §14 Retention, erasure and policy

| Question | Answer |
|---|---|
| Status | **NARROWED, and wider** on 18 December 2026 |
| What is unknown | Retention periods for message content, delivery events, consent history and logs; how a member erasure request reaches communication stores; the legal basis recorded for each message type. The new repositories added five stores to this question: the topic archive (§22), the WhatsApp message table in GymSales, the member and consent copy behind `member-aggregate`, the mailing-list provider's member list, and service logs that contain phone numbers, email addresses or message text. |
| Why it matters | Needed before any compliance statement can be made, and to size storage on a shared platform. |
| Evidence found | Retention rules that do exist: email attachments expire after seven days (`gf-app-infra/modules.tf:L2710-L2718`); a queue keeps a message one day and a dead-letter queue 14 days (`gf-app-infra/modules/sqs/variables.tf:L59-L63`, `gf-app-infra/modules/sqs/main.tf:L8`); routing-gateway access logs are kept 90 days (`gf-routing-infra/modules/http-apigw/main.tf:L94-L97`); the reporting database keeps seven days of backups (`gf-app-infra/configs/platform.tfvars:L135`); one stated TTL in push (`communications/cmd/push-notifications/interfaces/push_notifications_repository.go:L44-L46`); the `notifier-pusher` task cache expires after 30 days (`glofox/packages/notifier-pusher/src/Infra/Redis/RedisTaskCache.ts:L21-L24`). The bulk consent job skips anonymised members: `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L594-L610`. No purge or erasure handler was found in the communication services, and none for the WhatsApp table in GymSales (`gymsales/db/schema.rb:L984-L1006`). |
| Evidence missing | Data-retention policy, database-level TTL indexes, log retention settings, the Core API erasure flow, and what the archive endpoint keeps. |
| Who could clarify | Data protection and the database owners. Not identified. |
| Question to ask | "When a member is erased in the Core API, what happens to `message_transactions`, `email_messages`, `sms_inbound_messages`, `user_consents_history`, the pusher logs, the MySQL reporting rows, the topic archive, the audience copy, the mailing list and the WhatsApp history in GymSales?" |

## §15 Parts of `automations` not analysed

| Question | Answer |
|---|---|
| Status | **NARROWED** in the second pass of 18 December 2026. It was OPEN |
| What is unknown | How a trigger's next execution date is calculated, the individual target finders, workflow creation and its validators, and the template editor in detail. The task action was read in the second pass: it creates a task for staff in a task-management service and sends nothing ([29](29-in-app-deep-dive.md), section B.4; what that service does is gap §25). Scheduling, quiet hours, recipient limits, duplicate guards, campaigns and enterprise campaigns were read on 17 December 2026 and are described in [23](23-automations-send-decisions.md). |
| Why it matters | It decides when and how often messages are requested. The first version of this package read `automations` only as far as the messaging boundary, because the IPS scope statement leaves business triggers with each product, and then stated that no quiet hours existed. That statement was wrong; see the corrections list in the [README](README.md). |
| Evidence found | Executors, consent pre-check and publisher: see [02](02-overall-architecture.md) and the channel deep dives. Triggers, campaigns, audiences, limits and guards: see [23](23-automations-send-decisions.md). Module layout: `automations/settings.gradle:L1-L14`. The deployed queue definitions are now known: [24](24-messaging-infrastructure-and-alerting.md), section E.1. The repository is deployed as three services: the main one and two schedulers (`automations/.circleci/deployment-config/trigger-scheduler/platform.tfvars:L1-L3`). |
| Evidence missing | Nothing is missing from the repository. |
| Who could clarify | `@glofoxinc/connect` per `automations/.github/CODEOWNERS:L1`. |
| Question to ask | "Which trigger types generate the most messages? Are the fixed quiet hours of 09:00 to 20:00 and the recipient limits per trigger run still the intended values, and should quiet hours apply to campaigns too?" |

## §16 Other Twilio integrations and other products

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026 |
| What is unknown | Whether Twilio is used anywhere beyond the six places now found. How Ignite, Commerce and other products named in the IPS template handle communications. |
| Why it matters | A participant in the meeting said six code locations use Twilio while another knew of two (CONTEXT ONLY). A shared platform needs the full list. |
| Evidence found | Six locations in the analysed repositories: `communications` (SMS send and provisioning), `gopkg` Desk (provisioning), `horus` (signature validation), `api` (webhook only), `notifier-pusher` (SMS through Twilio Notify, `glofox/packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts:L59-L72`) and `gymsales` (WhatsApp, `gymsales/app/workers/external_whatsapp_sender_worker.rb:L95-L96`). The count equals the number given in the meeting. Whether they are the same six is not confirmed. See [09](09-provider-integrations.md). |
| Evidence missing | Any other repository. Other products were not provided, apart from the WhatsApp path of GymSales. |
| Who could clarify | Whoever made the count in the meeting. |
| Question to ask | "Are these the six code locations you meant, and are there others?" |

## §17 Architecture documents outside the repositories

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | The architecture decision records, Confluence pages and Miro boards mentioned in the meeting. |
| Why it matters | They would explain why things are the way they are, which code cannot. They were described as possibly out of date. |
| Evidence found | `gopkg/adr` holds ten decision records, none about communications. `notifier-pusher` holds its own decision records, three of them general (`glofox/packages/notifier-pusher/adr/0001_purpose.md:L1-L34`); they are used in [26](26-notifier-pusher-and-horus-sms.md). The transcript mentions a central decision-record repository, Confluence and Miro (CONTEXT ONLY). |
| Evidence missing | The documents themselves. They were not provided and were not fetched for this analysis. |
| Who could clarify | The meeting participants who offered them. |
| Question to ask | "Can you share links to the decision records for the creation of the communications service and for consent?" |

## §18 Provider behaviour that code cannot show

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | How each provider is configured on its own side: whether Twilio's own opt-out handling is enabled on the messaging services and which sender it picks from a pool; SendGrid suppression lists, domain authentication and the inbound-parse and event-webhook settings; how FCM and APNs treat the tokens Glofox keeps sending to after a failure; the settings of the Twilio Notify services and of the WhatsApp senders on the GymSales side. |
| Why it matters | Glofox code records bounces, complaints and dead tokens but does not act on them, so the real protection against repeated sends to bad addresses is whatever the provider does. Carrier-level opt-out can disagree with Glofox consent. |
| Evidence found | Glofox sends to a messaging service, not a number: `communications/cmd/communications/internal/twilio/sms.go:L58-L74`. Bounce and spam events are stored only: `communications/cmd/communications-reports/internal/usecases/webhook/handler.go:L60-L87`. Token failures are logged only: `communications/cmd/push-notifications/usecases/notification/consumer.go:L588-L605`. A 4xx from GymSales is treated as a final, silent outcome: `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L622-L637`; what the common 4xx answers mean is now known ([28](28-gymsales-side-of-whatsapp.md), section D). |
| Evidence missing | Provider console settings and provider-side logs. No provider API was called for this analysis. |
| Who could clarify | Whoever administers the Twilio, SendGrid, Firebase and Apple developer accounts. Not identified. |
| Question to ask | "Is Twilio Advanced Opt-Out on for our messaging services? Does SendGrid suppress bounced and complained addresses for every sub-user? How often do APNs certificates expire unnoticed?" |

## §19 The `member-aggregate` service

*Added on 17 December 2026.*

| Question | Answer |
|---|---|
| Status | **NARROWED** on 18 December 2026. The remaining part is §20 |
| What was unknown | How an audience is defined, stored and kept up to date; which member attributes the service holds; how fresh its data is; what it returns for a member who has since left or opted out. |
| What was found | An audience is a saved set of filters in a separate `audiences` service. `member-aggregate` evaluates the filters on every request, through a query engine, against a member copy and a data lake. It returns active members only, with contact details and three consent flags. It does not filter by consent unless the caller asks. Full description in [27](27-users-auth-and-audience-services.md), section D. |
| Evidence | `member-aggregate/cmd/audiences/domain/audience_response.go:L3-L23`, `member-aggregate/cmd/member-aggregate/usecase/users_finder.go:L45-L75`, `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L167-L197`. |
| What remains | Freshness. See §20. |
| Who could clarify | `@glofoxinc/crm-ops` per `member-aggregate/CODEOWNERS:L1-L2`. |
| Question to ask | See §20. |

## §20 The data pipeline behind audiences

*Added on 18 December 2026.*

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | How the member-aggregate database and the data lake are filled from the Core database, and with what delay. |
| Why it matters | A campaign considers whoever the copy says is an active member matching the filters. A member who left, or who should newly match, is handled correctly only once the change has arrived. Consent and contact details are read again at send time, so the copy decides who is considered, not whether a message is allowed. |
| Evidence found | The service only reads (`member-aggregate/cmd/member-aggregate/main.go:L101-L127`). Catalog and schema names: `member-aggregate/cmd/member-aggregate/config/trino.go:L3-L17`. A hand-off note names a data-replication product for another table of the same database (`member-aggregate/docs/handoffs/CRMO-178.md:L9-L12`, Documentation). |
| Evidence missing | The pipeline definition and any statement of its delay. |
| Who could clarify | `@glofoxinc/crm-ops` per `member-aggregate/CODEOWNERS:L1-L2`, and the owners of the analytics platform. The latter are not identified. |
| Question to ask | "How quickly does a change to a member, such as leaving, a status change or an opt-out, reach the tables that member-aggregate queries?" |

## §21 Services seen in infrastructure but not analysed

*Added on 18 December 2026.*

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | What three services do with communication data. `php-parity` receives, in the test route table, the register path and a notifications path. `bulk-updates` has queues for email templates and workflows and commands for campaigns. A consumer of `CONSENT_UPDATED` for CRM integrations exists as a queue. Added in the second pass of 18 December: a sign-up service with a public prefix; a GoHighLevel integration with five production routes, a topic and a queue; three more queues, a public prefix and one alarm for the external CRM integration, and an event in the contract library for a user created in a third-party system, with consent; an integrators API with a public prefix. |
| Why it matters | Each could be another writer of templates, another trigger of messages or another recipient of consent data. |
| Evidence found | `php-parity`: `gf-app-infra/variables.tf:L1325`, `gf-routing-infra/configs/routes/apigw-routing-non-plat.tfvars:L596-L599`. `bulk-updates`: `gf-app-infra/variables.tf:L1289`, queue alarms for email templates and workflows that report to the automations topic (`gf-cloudwatch-alarms/modules.tf:L928-L967`), and campaign commands in the contract library (`communications/vendor/github.com/glofoxinc/message-libs-go/publisher/bulk_updates_create_campaigns_bulk_update.go:L1-L20`). Consent queue: `gf-app-infra/modules.tf:L2414-L2427`. Second pass: `gf-v3-infra/modules/http-api-gateway/main.tf:L205-L218`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1355-L1374`, `gf-app-infra/modules.tf:L3257-L3276`, `gf-app-infra/modules.tf:L2374-L2446`, `gf-cloudwatch-alarms/modules.tf:L2216-L2230`, `communications/vendor/github.com/glofoxinc/message-libs-go/messages/crmintegrations/crmIntegrationUserCreatedV1.go:L9-L49`, `gf-v3-infra/modules/http-api-gateway/main.tf:L862-L867`. See [33](33-forms-deep-dive.md), section B.7. |
| Evidence missing | The source of all three. |
| Who could clarify | The names of the alarm topics suggest squads, but no `CODEOWNERS` evidence was read for these services. Not identified. |
| Question to ask | "What does bulk-updates change in email templates and campaigns, and does php-parity send or trigger any message?" Second pass: "Do sign-up or lead forms post to the sign-up service, and do the GoHighLevel and external CRM integrations create leads, consent or messages in Glofox?" |

## §22 The topic archive

*Added on 18 December 2026.*

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | What the endpoint behind the archive stream stores, where, who can read it and for how long. Also the exact form of the subscription. |
| Why it matters | In production the command topics are archived. Commands contain message text, and some contain a sign-in code or a password-reset link. |
| Evidence found | `gf-app-infra/modules.tf:L450-L462`, `gf-app-infra/modules/kinesis-firehose/main.tf:L71-L89`, `gf-app-infra/configs/platform.tfvars:L112`, `gf-app-infra/modules.tf:L2364-L2372`. See [24](24-messaging-infrastructure-and-alerting.md), section F. |
| Evidence missing | The receiving function and its store; the shared topic module that creates the subscription. |
| Who could clarify | `@glofoxinc/SRE` is the only infrastructure owner named in a `CODEOWNERS` file, and that file belongs to another repository. Not identified for this one. |
| Question to ask | "What does the topic archive keep, for how long, who can query it, and are one-time codes and reset links excluded?" |

## §23 Shared Terraform modules

*Added on 18 December 2026.*

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | The content of the modules fetched from other repositories: the topic module (access policy, archive subscription), the alarm module (evaluation periods, missing-data handling defaults), the Slack notifier module and the service-discovery module. |
| Why it matters | "Who may publish a command" and "how long must a queue be slow before an alarm fires" are both decided there. |
| Evidence found | The references: `gf-app-infra/modules.tf:L2364-L2365`, `gf-cloudwatch-alarms/modules/sqs-alarms/main.tf:L4-L5`, `gf-cloudwatch-alarms/modules.tf:L197-L198`, `gf-app-infra/modules.tf:L289-L296`. |
| Evidence missing | The four module repositories. |
| Who could clarify | The infrastructure owners. Not identified. |
| Question to ask | "Can the topic and alarm modules be shared, or can someone state the topic policy and the default alarm period?" |

## §24 The live class link service

*Added in the second pass of 18 December 2026.*

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | What a member reaches after opening the join link of an online class: a page, a redirect to a stream held elsewhere, or a hosted stream. How the token in the link is checked, whether a link can be reused or shared, and what is logged. |
| Why it matters | It is the only video capability found, and everything a member experiences of it is in this service. The token is a hash that never changes. |
| Evidence found | Topic, queue, function, gateway with a signature check and a domain: `gf-app-infra/modules.tf:L881-L946`. The code that builds the link is at `api/app/Glofox/Domain/Events/Generators/OnlineEventUrlGenerator.php:L29-L51`. No alarm for the queue or the function was found. See [32](32-video-deep-dive.md), section B.2. |
| Evidence missing | The source of the service. |
| Who could clarify | `@glofoxinc/bookings` owns the Core API folders for classes and rooms (`api/CODEOWNERS:L85`, `api/CODEOWNERS:L88`). The owner of the service itself is not identified. |
| Question to ask | "Where is the live class link service, does Glofox host any stream, and how long is a join link valid?" |

## §25 The task-management service

*Added in the second pass of 18 December 2026.*

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | What happens to a task after `automations` creates it: who sees it, whether staff get a notification on any channel, how it is closed, and whether a task can trigger a message. |
| Why it matters | A task is the product's way of asking staff to call or write to a member. If it notifies staff, that is one more sender. |
| Evidence found | The call from `automations`: `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiTaskManagementClient.java:L50-L72`. A public prefix: `gf-v3-infra/modules/http-api-gateway/main.tf:L640-L653`. Two events in the contract library that name the service: `communications/vendor/github.com/glofoxinc/message-libs-go/messages/taskmanagement/memberJourneyAddedV1.go:L84-L86`. See [29](29-in-app-deep-dive.md), section B.4. |
| Evidence missing | The source of the service, and of the backend named `tags`. |
| Who could clarify | Not identified. |
| Question to ask | "Does task management notify staff when a task is created or due, and on which channel?" |

## §26 What stands behind an agreement link

*Added in the second pass of 18 December 2026.*

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | The agreement viewer that the Core API redirects to, what the document provider's page asks of the visitor, what the provider stores and for how long, and its account settings. |
| Why it matters | The link in a signature email names the member, the location and the document and carries no token, and the route behind it is public. Whether that is enough to see or sign a member's agreement depends on pages that were not available. |
| Evidence found | `api/app/Glofox/Domain/ElectronicAgreements/Services/AgreementRedirectUrlGenerator.php:L23-L44`, `api/app/Glofox/Domain/ElectronicAgreements/Http/ElectronicAgreementsController.php:L365-L409`, `api/app/Glofox/Http/Requests/Middlewares/AllowPublicRoutes.php:L46-L48`. See [33](33-forms-deep-dive.md), sections B.1 and F. |
| Evidence missing | The viewer's source; the provider's configuration. Nothing was called or tested. |
| Who could clarify | `@glofoxinc/agreements` per `api/CODEOWNERS:L84`. |
| Question to ask | "What does a visitor need, besides the link, to view or sign an agreement?" |

## §27 Who asks for a cancellation-request email

*Added in the second pass of 18 December 2026.*

| Question | Answer |
|---|---|
| Status | **OPEN** |
| What is unknown | Which service publishes the two cancellation-request commands, where the member fills in the reason, and whether the studio is told in any way other than a copy of the member's email. |
| Why it matters | The request is a member-facing flow whose only visible outcome is one email. In some countries the way a cancellation is acknowledged is regulated; whether this flow meets such rules is a legal question that code cannot answer. |
| Evidence found | The queue filter and the handler: `gf-app-infra/modules.tf:L1596-L1609`, `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/RouteInstantActionEventCommandHandler.java:L109-L134`. A search for the command names found them only in `automations` and in the queue definition. See [33](33-forms-deep-dive.md), section B.6. |
| Evidence missing | The publisher. |
| Who could clarify | `@glofoxinc/connect` for the consumer, per `automations/.github/CODEOWNERS:L1`. The publisher's owner is not identified. |
| Question to ask | "Which service sends the cancellation-request commands, and how is the studio expected to act on a request?" |

---

## Sections of this package that are incomplete

| Document | What is incomplete | Why |
|---|---|---|
| [03](03-sms-deep-dive.md) | Which of the two SMS paths the dashboard uses | §2, §7 |
| [04](04-email-deep-dive.md), section C.7 | Core API notification tasks and time-based triggers are listed but not traced | §13 |
| [05](05-push-notifications-deep-dive.md), section C.4 | The Core API send-to-devices action is routed to `php-parity` in production, so which code serves it is unknown. The Core API feed route was read in the second pass of 18 December ([29](29-in-app-deep-dive.md), section B.1); its device routes were not compared with the newer ones | §13, §21 |
| [06](06-whatsapp-deep-dive.md), [28](28-gymsales-side-of-whatsapp.md) | Provider-side settings; whether delivery statuses reach Glofox | §5, §18 |
| [10](10-tenant-configuration.md) | Flag values, schema contents, allowances, partner subscriptions | §8 |
| [14](14-security-and-compliance.md) | Encryption at rest for MongoDB; who may publish commands; what the archive keeps | §10, §22, §23 |
| [21](21-ips-template-prefill-glofox.md) | Sections 12, 15 and 16 of the template for every feature | §9; opinions are not in code |
| [23](23-automations-send-decisions.md) | Next-execution-date calculation and the target finders | §15 |
| [24](24-messaging-infrastructure-and-alerting.md) | Alarm evaluation periods; topic policies | §23 |
| [25](25-gateway-routing-and-exposure.md) | Client behaviour; the `php-parity` backend | §7, §21 |
| [26](26-notifier-pusher-and-horus-sms.md) | A booking-partner runtime, apart from one task, and two brand runtimes were not read; what publishes the "sync users" action is not found. The Intercom runtime was read in the second pass of 18 December | §8 |
| [27](27-users-auth-and-audience-services.md) | Freshness of audience data; whether the `users` registration route serves production | §4, §20 |
| [29](29-in-app-deep-dive.md) | What happens to a staff task; which feed route each app version calls | §7, §25 |
| [32](32-video-deep-dive.md) | Everything after a join link is opened | §24 |
| [33](33-forms-deep-dive.md) | The signing page; the publisher of cancellation requests; the forms themselves, which are in front ends | §7, §26, §27 |
