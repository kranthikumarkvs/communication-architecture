# 17 — Unknowns and gaps

Everything that could not be established from the five repositories. Each gap answers the same six questions. A team is named only where a `CODEOWNERS` file names it; otherwise the row says which repository or kind of owner could clarify, without guessing who that is.

"Not found" in this package always means "not found in the analysed repositories". It is not evidence that the capability does not exist elsewhere.

## Summary

| § | Gap | Impact on an IPS decision |
|---|---|---|
| 1 | The `notifier-pusher` service | High. Probably where event-driven transactional notifications are produced |
| 2 | Which SMS send path is live | High. Two implementations with different consent and reliability behaviour |
| 3 | Production queue configuration | High. Decides loss versus endless retry |
| 4 | The `users` service | Medium. Owns device registration writes and two email triggers |
| 5 | GymSales internals | High for WhatsApp |
| 6 | Priority email path | Low |
| 7 | Front ends and gateway routing | Medium. Decides which legacy endpoints are really in use and what is exposed |
| 8 | Runtime configuration and data | Medium |
| 9 | Volumes, peak load, cost, adoption | High for sizing; not derivable from code |
| 10 | Infrastructure definitions | Medium |
| 11 | Monitoring, alerting, runbooks, incidents | Medium |
| 12 | Ownership and responsibilities | Medium |
| 13 | Legacy paths still in use | Medium |
| 14 | Retention, erasure and policy | High for compliance work |
| 15 | Parts of `automations` not analysed | Low for IPS scope |
| 16 | Other Twilio integrations and other products | Medium |
| 17 | Architecture documents outside the repositories | Low; context only |
| 18 | Provider behaviour that code cannot show | Medium |

### Gap categories and where they are covered

| Category | Sections |
|---|---|
| Missing repositories | §1, §4, §5, §7, §16 |
| Unresolved service dependencies | §1, §2, §4, §6 |
| Unavailable configurations | §3, §8, §10 |
| External systems not represented in code | §5, §17, §18 |
| Unverified provider behaviour | §5, §18 |
| Unclear tenant-specific behaviour | §8, §13 |
| Missing operational visibility | §9, §11 |
| Incomplete workflow traces | §1, §2, §4, §5, and the table at the end |
| Questions requiring engineering confirmation | Every section ends with one |

---

## §1 The `notifier-pusher` service

| Question | Answer |
|---|---|
| What is unknown | What `notifier-pusher` does with the events it consumes, which channels it sends on, and whether it calls providers itself or goes through `communications`. |
| Why it matters | The contract shows it subscribed to dozens of booking, membership, access and service events. That is the profile of the component that sends booking confirmations, reminders and similar transactional messages. None of the analysed code produces those. Without it, "trigger to delivery" for transactional notifications is incomplete. It is also listed as a consumer of `SMS_TRIGGERED` and of `MOBILE_NOTIFICATION_INITIATED`, so it may be a second SMS sender and a second push consumer. |
| Evidence found | Consumer definition with queue name and event list: `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/notifier_pusher_notifier_pusher.go:L79-L114`, `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/notifier_pusher_notifier_pusher.go:L192`, `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/notifier_pusher_notifier_pusher.go:L348`. Horus exposes an endpoint for reporting SMS failures back to it, and a code comment says a "Notifier service" is its caller: `horus/app/src/messages/routes/apiKeyAuthenticated/v1/messages.ts:L13-L21`, `horus/app/src/messages/routes/nonAuthenticated/messageReports.ts:L61`. That fits a separate service doing the Twilio call for the Horus path (PARTIALLY VERIFIED). The push delivery database is named after a "pusher": `communications/.circleci/deployment-config/push-notifications/platform.tfvars:L60`. |
| Evidence missing | The service's source, its deployment configuration, its provider credentials, and whether both it and `push-notifications` are subscribed to the same push event in production. |
| Who could clarify | The repository that contains `notifier-pusher`. Not identified in the provided material. |
| Question to ask | "Where is the `notifier-pusher` source? Which events does it turn into SMS, email or push today, through which provider calls, and does it check consent? Is it still subscribed to `MOBILE_NOTIFICATION_INITIATED` alongside `push-notifications`?" |

## §2 Which SMS send path is live

| Question | Answer |
|---|---|
| What is unknown | Whether dashboard and automation SMS traffic goes through `communications` (`SendSMSV1` command, Twilio called by `communications`) or through Horus (`SMS_TRIGGERED` event, Twilio called by an unknown consumer), or a mix by location or feature. |
| Why it matters | The two paths differ in consent checks, credit accounting order, records written and failure behaviour. Volumes, incident analysis and migration planning all depend on knowing the split. |
| Evidence found | Both are complete in code. `communications`: `communications/cmd/communications/internal/usecases/sendsms/apihandler.go:L37-L43`. Horus: `horus/app/src/messages/routes/jwtAuthenticated/v1/messages.ts:L22-L34`, `horus/app/src/messages/services/messageService.ts:L77-L113`. `automations` uses the `communications` path only: `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/sms/SMSActionExecutor.java:L125-L153`. The meeting transcript says SMS sending was centralised in the communications service this quarter (CONTEXT ONLY); the Horus endpoints are still in code. |
| Evidence missing | Front-end code or gateway routing that shows which endpoint the dashboard calls; traffic data. |
| Who could clarify | The owners of the `communications` repository: `@glofoxinc/connect` per `communications/CODEOWNERS:L1-L2`. |
| Question to ask | "For manual SMS from the dashboard today, which endpoint is called: Horus `POST /branches/:branchId/messages` or `POST /communications/v1/sms/send`? Is any production traffic still published as `SMS_TRIGGERED`?" |

## §3 Production queue configuration

| Question | Answer |
|---|---|
| What is unknown | For each SQS queue: whether a dead-letter queue exists, the maximum receive count, message retention, and the SNS subscription filter policy. |
| Why it matters | The application never gives up on a failing command; it returns it to the queue. The redrive policy alone decides whether a poison command loops until it expires or is parked. Filter policies decide which queue receives which command; a wrong one silently drops a channel. |
| Evidence found | Consumer behaviour: `communications/vendor/github.com/glofoxinc/message-libs-go/sqs/driver_v1.go:L160-L199`. A local-development script with filter policies: `communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L55-L117`. That script's consent filter value does not match the event name the publisher uses (`communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L93`, `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/communications_perform_location_consent_update.go:L18-L22`), which shows the script is not a reliable copy of production. A comment in an `automations` local script says a deployed queue has a dead-letter queue with a receive count of two: `automations/docker/localstack/automations.sh:L9-L33`. |
| Evidence missing | Terraform or CloudFormation for topics, queues and subscriptions. |
| Who could clarify | Whoever owns the infrastructure modules referenced by the deployment variable files. Not identified in the provided material. |
| Question to ask | "Can we see the infrastructure definition for the communications queues and their SNS subscriptions, including redrive policy and filter policy? Who watches the dead-letter queues?" |

## §4 The `users` service

| Question | Answer |
|---|---|
| What is unknown | How device registrations are written to the member record; when `SEND_EMAIL_FROM_TEMPLATE` and `NEW_MEMBER_ADDED` are published and with what data. |
| Why it matters | Push depends on the device being on the member record. Welcome and staff-notification emails start in this service. |
| Evidence found | `push-notifications` only publishes the registration event: `communications/cmd/push-notifications/usecases/device/service.go:L27-L40`. Contract entries: `communications/vendor/github.com/glofoxinc/message-libs-go/consumer/users_standard.go:L27-L50`, `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/users_send_email_from_template.go:L18-L22`, `communications/vendor/github.com/glofoxinc/message-libs-go/publisher/users_new_member_added.go:L18-L22`. `communications` accepts the template command only from this source: `communications/cmd/communications/internal/usecases/sendmail/from_template.go:L108-L116`. |
| Evidence missing | The `users` service source. |
| Who could clarify | The repository that contains the `users` service. Not identified. |
| Question to ask | "Where does the `users` service live, and does it keep one device per member or several? Which flows publish `SEND_EMAIL_FROM_TEMPLATE`?" |

## §5 GymSales internals

| Question | Answer |
|---|---|
| What is unknown | Which WhatsApp provider GymSales uses; how a location's number is onboarded; how templates are created and approved; whether the 24-hour session rule is enforced; where message history is stored and for how long; delivery and read receipts; cost per message. |
| Why it matters | Every WhatsApp requirement in the IPS template sits behind this boundary. Glofox code only shows a thin client. |
| Evidence found | Client endpoints: `communications/cmd/communications/internal/gymsales/client.go:L22-L28`. Session window is displayed, not enforced: `communications/cmd/communications/internal/usecases/whatsapp/conversations/service.go:L114-L122`. The transcript says WhatsApp was reused from another product because a customer required it, that the other product may be retired, and that a direct integration is being considered (CONTEXT ONLY). |
| Evidence missing | GymSales source, API documentation and provider contract. |
| Who could clarify | The GymSales product team. Not identified in the provided repositories. |
| Question to ask | "Which provider and account model does GymSales use for WhatsApp? Who approves templates, and what happens to a free-text message sent outside the session window?" |

## §6 Priority email path

| Question | Answer |
|---|---|
| What is unknown | Whether anything publishes email with the high-priority marker, and whether the priority queue exists in production. |
| Why it matters | If nothing uses it, transactional email competes with campaign email on one queue. |
| Evidence found | Consumer and runtime flag: `communications/cmd/communications/internal/queue/email_priority_consumer.go:L31-L63`, `communications/cmd/communications/internal/runtimeflags/flags.go:L20-L30`. Local filter on a `message_group` attribute: `communications/docker/communications/localstack-init-scripts/01-communication-queues.sh:L63-L69`. No publisher sets that attribute in the five repositories. |
| Evidence missing | The publisher, and the production subscription. |
| Who could clarify | `@glofoxinc/connect` per `communications/CODEOWNERS:L1-L2`. |
| Question to ask | "Which service sets `message_group=high-priority`, and for which emails?" |

## §7 Front ends and gateway routing

| Question | Answer |
|---|---|
| What is unknown | Which API each client calls; how the gateway routes paths that are implemented in two services; which routes are reachable from the internet. |
| Why it matters | Several paths exist twice: Core API message-template and push routes are re-implemented in `communications` and `push-notifications`. Security observations about unauthenticated routes depend on exposure. |
| Evidence found | Duplicate implementations: `api/app/Config/routes/2.0/messages.php:L4-L31` and `communications/cmd/communications/internal/usecases/messages/apihandler.go:L29-L51`; `api/app/Config/routes/2.3/notifications.php:L7-L10` and `communications/cmd/push-notifications/usecases/pushnotification/legacy_http_group_message.go:L21-L31`. Server-level JWT enforcement is off: `communications/.circleci/deployment-config/communications/platform.tfvars:L40`. |
| Evidence missing | Dashboard, member app and Desk front-end code; API gateway or load-balancer rules. |
| Who could clarify | Owners of the gateway configuration and of the front-end repositories. Not identified. |
| Question to ask | "For each path that exists in both the Core API and a newer service, which one receives production traffic? Is `/v1/status_range/…` on `push-notifications` reachable from outside the private network?" |

## §8 Runtime configuration and data

| Question | Answer |
|---|---|
| What is unknown | Feature-flag values per location; the contents of the consent schema documents; which locations are on which schema; WhatsApp allowance records and who creates them; the inbound and status URLs registered on each location's Twilio resources. |
| Why it matters | Several behaviours switch on these values: unsubscribe confirmation, WhatsApp visibility, whether consent history is kept, which webhook receiver is used. |
| Evidence found | Flag keys: `communications/pkg/flag/interfaces/flags.go:L8-L15`. Read-only repositories for schemas and allowances: `communications/cmd/communications/internal/repo/consent_schemas/repo.go:L26`, `communications/cmd/communications/internal/repo/message_allowances/repo.go:L29-L39`. A bulk tool exists to rewrite Twilio inbound URLs: `communications/cmd/communications/commands/update-webhook-handler-url/README.md:L1-L10`. |
| Evidence missing | Database contents and flag-service state. Not inspected by design. |
| Who could clarify | `@glofoxinc/connect` for the communications data; the flag-service owners for flag state. |
| Question to ask | "How many locations use a non-default consent schema? Who provisions `message_allowances`? Do all Twilio messaging services now point at the `communications` inbound URL?" |

## §9 Volumes, peak load, cost and adoption

| Question | Answer |
|---|---|
| What is unknown | Monthly volume per channel, busiest periods, peak rate, growth, delivered-versus-failed ratios, provider spend, number of tenants, WhatsApp adoption. |
| Why it matters | IPS template sections 12 and 13 ask for them, and capacity design depends on them. |
| Evidence found | Only capacity settings: consumer batch size and autoscaling limits (`communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L8-L18`), and manual metric-gathering scripts that query the tracing platform (`communications/cmd/communications/commands/gather-honeycomb-sms-metrics/README.md:L1-L10`). |
| Evidence missing | Any measured number. Source code contains none. |
| Who could clarify | Whoever runs the metric-gathering scripts and owns the provider accounts. Not identified. |
| Question to ask | "Can you share the latest SMS and communications metrics exports, and the provider usage reports for the last twelve months?" |

## §10 Infrastructure definitions

| Question | Answer |
|---|---|
| What is unknown | Network exposure of each service, encryption at rest for MongoDB and MySQL, backup and retention, regions, IAM policies on topics and queues. |
| Why it matters | Several security observations (who can publish commands, whether stored provider tokens are encrypted) are answered by infrastructure, not code. |
| Evidence found | Deployment variable files with container counts, queue and topic names a service may access, and secret paths: `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L20-L35`. One region appears in these files. |
| Evidence missing | The infrastructure modules those variable files feed. |
| Who could clarify | Infrastructure or platform owners. Not identified. |
| Question to ask | "Which principals may publish to the communications commands topic? Are the Core and Communications databases encrypted at rest and are backups retained beyond the application's own data?" |

## §11 Monitoring, alerting, runbooks and incidents

| Question | Answer |
|---|---|
| What is unknown | Dashboards, alert thresholds, on-call rota, runbooks, incident history, service-level objectives. |
| Why it matters | IPS template sections 9 and 14. Code shows what is emitted, not what anyone watches. |
| Evidence found | Signals and Slack alerts listed in [13](13-observability-and-operations.md). A script that turns Slack SMS alerts into a weekly summary: `communications/cmd/communications/commands/slack-alerts-to-notion/README.md:L1-L10`. |
| Evidence missing | Monitoring-platform configuration and operational documents. |
| Who could clarify | `@glofoxinc/connect` per `communications/CODEOWNERS:L1-L2`. |
| Question to ask | "Which alerts page someone today for communications, and what were the last three incidents?" |

## §12 Ownership and responsibilities

| Question | Answer |
|---|---|
| What is unknown | Team names, people, and how responsibilities are split between engineering, support and onboarding. |
| Why it matters | IPS template Part A. |
| Evidence found | `communications/CODEOWNERS:L1-L2` assigns the whole repository to `@glofoxinc/connect`. In `api`, the same handle owns the communications, notifications and consent paths (`api/CODEOWNERS:L79`, `api/CODEOWNERS:L106`, `api/CODEOWNERS:L140-L141`), and `@glofoxinc/locations-squad` owns dictionaries (`api/CODEOWNERS:L83`). |
| Evidence missing | `automations` is assigned to the same handle (`automations/.github/CODEOWNERS:L1`). No `CODEOWNERS` file was found in `horus` or `gopkg`. Human contacts are not in code. |
| Who could clarify | The organisation chart; not a repository. |
| Question to ask | "Who is the contact for SMS provisioning in Desk and for Horus message reports?" |

## §13 Legacy paths still in use

| Question | Answer |
|---|---|
| What is unknown | Whether these still carry production traffic: the Core API SMTP fallback, the Core API Twilio webhook, Core API push routes, Horus status-callback receivers, Desk's own Twilio client, the Mailchimp integration. |
| Why it matters | Each is a second implementation of something `communications` does, with different controls. They decide the real scope of a migration. |
| Evidence found | SMTP fallback: `api/app/Glofox/Domain/Transactional/Sender.php:L91-L101`. Twilio webhook: `api/app/Config/routes/2.2/webhooks.php:L14-L23`. Push routes: `api/app/Config/routes.php:L383-L389`. Horus receivers: `horus/app/src/messages/routes/nonAuthenticated/messageReports.ts:L43-L73`. Desk Twilio client: `gopkg/pkg/clients/sms/sms-setup.go:L84-L200`. Mailchimp routes: `api/app/Config/routes/2.2/webhooks.php:L3-L12`. The `api` README describes the monolith as being retired capability by capability (`api/README.md:L22-L26`, Documentation). The transcript says the direct SendGrid use in the monolith was removed (CONTEXT ONLY; the fallback code is still present). |
| Evidence missing | Traffic data per route. |
| Who could clarify | `@glofoxinc/connect` for the `api` communications paths. |
| Question to ask | "Which of these legacy paths had traffic in the last 30 days?" |

## §14 Retention, erasure and policy

| Question | Answer |
|---|---|
| What is unknown | Retention periods for message content, delivery events, consent history and logs; how a member erasure request reaches communication stores; the legal basis recorded for each message type. |
| Why it matters | Needed before any compliance statement can be made, and to size storage on a shared platform. |
| Evidence found | One stated TTL: `communications/cmd/push-notifications/interfaces/push_notifications_repository.go:L44-L46`. The bulk consent job skips anonymised members: `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L594-L610`. No purge or erasure handler in the communication services. |
| Evidence missing | Data-retention policy, database-level TTL indexes, log retention settings, the Core API erasure flow. |
| Who could clarify | Data protection and the database owners. Not identified. |
| Question to ask | "When a member is erased in the Core API, what happens to `message_transactions`, `email_messages`, `sms_inbound_messages`, `user_consents_history`, the pusher logs and the MySQL reporting rows?" |

## §15 Parts of `automations` not analysed

| Question | Answer |
|---|---|
| What is unknown | Trigger types, audience selection, scheduling rules, enterprise campaigns, target limits and the template editor in detail. |
| Why it matters | The IPS scope statement leaves automation and business triggers with each product, so this was read only as far as the messaging boundary. It still decides when and how often messages are requested. |
| Evidence found | Executors, consent pre-check and publisher were analysed; see [02](02-overall-architecture.md) and the channel deep dives. Module layout: `automations/settings.gradle:L1-L14`. |
| Evidence missing | Nothing is missing from the repository; it was not in scope. |
| Who could clarify | `@glofoxinc/connect` per `automations/.github/CODEOWNERS:L1`. |
| Question to ask | "Which trigger types generate the most messages, and are there send-time or frequency rules inside automations that IPS should know about?" |

## §16 Other Twilio integrations and other products

| Question | Answer |
|---|---|
| What is unknown | Whether Twilio is used anywhere beyond the four places found. How Ignite, Commerce and other products named in the IPS template handle communications. |
| Why it matters | A participant in the meeting said six code locations use Twilio while another knew of two (CONTEXT ONLY). A shared platform needs the full list. |
| Evidence found | Four locations in the provided repositories: `communications` (send and provisioning), `gopkg` Desk (provisioning), `horus` (signature validation), `api` (webhook only). See [09](09-provider-integrations.md). |
| Evidence missing | Any other repository. Other products were not provided. |
| Who could clarify | Whoever made the count in the meeting. |
| Question to ask | "Which six code locations use Twilio? Are any outside these five repositories?" |

## §17 Architecture documents outside the repositories

| Question | Answer |
|---|---|
| What is unknown | The architecture decision records, Confluence pages and Miro boards mentioned in the meeting. |
| Why it matters | They would explain why things are the way they are, which code cannot. They were described as possibly out of date. |
| Evidence found | `gopkg/adr` holds ten decision records, none about communications. The transcript mentions a central decision-record repository, Confluence and Miro (CONTEXT ONLY). |
| Evidence missing | The documents themselves. They were not provided and were not fetched for this analysis. |
| Who could clarify | The meeting participants who offered them. |
| Question to ask | "Can you share links to the decision records for the creation of the communications service and for consent?" |

## §18 Provider behaviour that code cannot show

| Question | Answer |
|---|---|
| What is unknown | How each provider is configured on its own side: whether Twilio's own opt-out handling is enabled on the messaging services and which sender it picks from a pool; SendGrid suppression lists, domain authentication and the inbound-parse and event-webhook settings; how FCM and APNs treat the tokens Glofox keeps sending to after a failure; what a GymSales 4xx means in each case. |
| Why it matters | Glofox code records bounces, complaints and dead tokens but does not act on them, so the real protection against repeated sends to bad addresses is whatever the provider does. Carrier-level opt-out can disagree with Glofox consent. |
| Evidence found | Glofox sends to a messaging service, not a number: `communications/cmd/communications/internal/twilio/sms.go:L58-L74`. Bounce and spam events are stored only: `communications/cmd/communications-reports/internal/usecases/webhook/handler.go:L60-L87`. Token failures are logged only: `communications/cmd/push-notifications/usecases/notification/consumer.go:L588-L605`. A 4xx from GymSales is treated as a final, silent outcome: `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L622-L637`. |
| Evidence missing | Provider console settings and provider-side logs. No provider API was called for this analysis. |
| Who could clarify | Whoever administers the Twilio, SendGrid, Firebase and Apple developer accounts. Not identified. |
| Question to ask | "Is Twilio Advanced Opt-Out on for our messaging services? Does SendGrid suppress bounced and complained addresses for every sub-user? How often do APNs certificates expire unnoticed?" |

---

## Sections of this package that are incomplete

| Document | What is incomplete | Why |
|---|---|---|
| [03](03-sms-deep-dive.md) | The Horus path stops at the published event | §1, §2 |
| [04](04-email-deep-dive.md) | Template-triggered and new-member emails start outside the provided code | §4 |
| [05](05-push-notifications-deep-dive.md) | Device persistence; possible second consumer | §1, §4 |
| [06](06-whatsapp-deep-dive.md) | Everything behind the GymSales API | §5 |
| [10](10-tenant-configuration.md) | Flag values, schema contents, allowances | §8 |
| [12](12-reliability-and-error-handling.md) | Attempt limits and dead-letter handling | §3 |
| [14](14-security-and-compliance.md) | Exposure of routes; encryption at rest | §7, §10 |
| [21](21-ips-template-prefill-glofox.md) | Sections 12, 15 and 16 of the template for every feature | §9; opinions are not in code |
