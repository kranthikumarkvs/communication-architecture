# 23 — Automations: how sends are decided

Confidence for this document: CONFIRMED for the code paths cited. It was added on 17 December 2026 as a correction, after a comparison with a separate code-evidence map showed that the first version of this package had stopped at the messaging boundary of `automations` and had missed rules that decide *whether* and *when* a message is requested. See the corrections list in [README.md](README.md).

What this document covers: the part of `automations` that sits in front of the action executors described in the channel deep dives. What it does not cover is listed in section K.

**Update of 18 December 2026.** Two things this document had to leave open are now answered from added repositories. The `member-aggregate` service behind every audience has been read (section F, and [27](27-users-auth-and-audience-services.md), section D). The deployed queue definitions have been read (section I, and [24](24-messaging-infrastructure-and-alerting.md), section E.1). Nothing in `automations` itself was re-read.

## A. Summary

`automations` never sends a message itself. It decides that a recipient should get one and publishes a send command; `communications` does the rest ([02](02-overall-architecture.md)). Five things happen before that command is published, and each can stop or delay a message:

1. **Something starts the send**: a schedule, a business event, or a campaign started by staff.
2. **A recipient list is built**: by target finders that query the Core database, the memberships service and a `member-aggregate` service.
3. **A size limit is applied** to scheduled workflow triggers. If a trigger matches more recipients than its limit, the whole run is cancelled.
4. **Recipients already messaged are removed**, twice: when the list is built and again just before each send.
5. **Quiet hours** can hold back an event-driven message until the next morning.

Only then does the action executor run its consent check and publish the command ([03](03-sms-deep-dive.md), [04](04-email-deep-dive.md), [05](05-push-notifications-deep-dive.md), [06](06-whatsapp-deep-dive.md)).

## B. The three ways a send starts

| Start | Trigger | Queue it travels on | Evidence |
|---|---|---|---|
| Scheduled workflow trigger | Cron every 30 minutes picks triggers whose next execution date is due | `triggers-events`, then `actions-events` | `automations/interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/triggers/TriggerExecutionScheduler.java:L24-L29`, `automations/src/main/resources/application.properties:L82-L85` |
| Event trigger | One of three business events arrives | `event-triggers-events`, then `instant-actions-events` | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/EventBasedTriggerEventListener.java:L44-L71` |
| Campaign | Staff call `POST v3/automations/campaigns/start`, or a scheduled campaign message falls due | `campaign-messages-events`, then `campaign-actions-events` | `automations/interfaces/web/src/main/java/com/glofox/automations/interfaces/web/controllers/CampaignController.java:L35-L48`, `automations/interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/campaigns/CampaignMessageExecutionScheduler.java:L34-L58` |
| Enterprise campaign | Staff call `POST v3/automations/enterprise-campaigns/start` for several locations | `enterprise-campaigns-events`, then the campaign path above | `automations/interfaces/web/src/main/java/com/glofox/automations/interfaces/web/controllers/EnterpriseCampaignController.java:L23-L48` |

All internal events are sent straight to SQS queues, one queue per event type: `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/events/SQSPublisher.java:L111-L128`. Queue names come from configuration: `automations/src/main/resources/application.properties:L94-L102`.

```mermaid
flowchart TD
    CRON["Cron: triggers every 30 min"] --> TQ["triggers queue"]
    TQ --> TGT["Build recipient list"]
    TGT --> LIM{"More recipients than the limit?"}
    LIM -- yes --> CANCEL["Run cancelled, error returned to queue"]
    LIM -- no --> AQ["actions queue, one message per recipient"]
    EVT["Business event"] --> EVAL["Execution time evaluator"]
    EVAL -- "instant" --> IQ["instant actions queue"]
    EVAL -- "delayed, or held for quiet hours" --> EA[("event_actions")]
    EA -- "cron every minute" --> IQ
    CAMP["Campaign started or scheduled message due"] --> CMQ["campaign messages queue"]
    CMQ --> AUD["Audience from member-aggregate"]
    AUD --> CAQ["campaign actions queue, one message per recipient"]
    AQ --> GUARD{"Already messaged?"}
    IQ --> GUARD
    CAQ --> GUARD
    GUARD -- yes --> SKIP["Skipped"]
    GUARD -- no --> EXEC["Action executor: consent check, publish command"]
    EXEC --> REC[("target execution record")]
    EXEC --> SNS["communications commands topic"]
```

### B.1 Actions that are not a message chosen by staff

*Added in the second pass of 18 December 2026. The first version of this document listed the task action as not read.*

An action has one of three types: message, task, or instant message (`automations/triggers/src/main/java/com/glofox/automations/common/domain/entities/configurations/actions/ActionConfigurationType.java:L7-L12`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/ActionExecutorFactory.java:L37-L48`). Everything else in this document is about the first type.

| Type | What it does | Reaches a member? | Evidence |
|---|---|---|---|
| Task | Posts a task for staff to a task-management service: who it is about, a name, a type (Email, Call, SMS, To-Do or Sales-Meeting), notes, and a due time at the end of the day in the location's time zone. The type is a label; a task of type SMS sends no SMS | No. It reaches staff, through a service whose code was not provided | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/task/TaskActionExecutor.java:L75-L100`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiTaskManagementClient.java:L50-L72`, `automations/triggers/src/main/java/com/glofox/automations/triggers/domain/entities/configurations/actions/TaskType.java:L8-L16` |
| Instant message | Sends a fixed email at once when a member asks to cancel a membership or an add-on. The email goes to the member with the location in copy, is marked as not marketing, and comes from a template file in this repository | Yes, by email | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/RouteInstantActionEventCommandHandler.java:L109-L134`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/instant_actions/EmailInstantActionExecutor.java:L45-L50`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/message/email/InstantActionTemplateLoader.java:L41-L52` |

A task step is handled by the same command handler as a message step. The duplicate guard of section H runs before the executor is chosen, so a target already handled by the trigger gets no second task, and the execution is recorded afterwards with the task identifier (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L60-L71`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L96-L99`). No interaction is written on the member's timeline for a task (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L152-L155`). The consent check does not apply, because nothing is sent. Details, the default templates that contain tasks, and what is unknown about both types: [29](29-in-app-deep-dive.md), section B.4, and [33](33-forms-deep-dive.md), section B.6.

## C. Scheduled workflow triggers

| Step | What happens | Evidence |
|---|---|---|
| 1 | The scheduler pages through triggers that are due, 5,000 at a time, and starts each one | `automations/interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/triggers/TriggerExecutionService.java:L32-L75` |
| 2 | Starting a trigger publishes a trigger event and then moves the trigger's next execution date forward | `automations/triggers/src/main/java/com/glofox/automations/triggers/application/commands/initiate/InitiateTriggerCommandHandler.java:L47-L74` |
| 3 | The trigger listener runs the trigger: it asks for the recipients and publishes one action event per recipient | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/TriggerEventListener.java:L50-L90`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/triggers/execute/ExecuteTriggerCommandHandler.java:L38-L68` |
| 4 | The recipient list is built by a finder chosen by target type; recipients already targeted are removed; the size limit is checked | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/WorkflowTargetConnector.java:L33-L60` |
| 5 | The action listener executes the action for one recipient | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/ActionEventListener.java:L49-L97`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L54-L114` |

There are 23 target types, from birthdays and booking start dates to lead status and remaining credits: `automations/triggers/src/main/java/com/glofox/automations/triggers/domain/entities/TargetType.java:L1-L40`.

## D. Event triggers and quiet hours

Three event types feed the event-trigger queue. Anything else is rejected.

| Event | Workflow type it starts | Evidence |
|---|---|---|
| Member journey stage changed (lead, trial, member; "cold" is ignored) | Lead enquiry, lead trial, member | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/EventBasedEventFactory.java:L44-L48`, `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/EventBasedEventFactory.java:L76-L90` |
| First retriable payment failure, with the invoice ID | Payment failed | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/EventBasedEventFactory.java:L49-L57` |
| Member transfer complete, with the source location | Member transfer | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/EventBasedEventFactory.java:L58-L69` |

For each event, the evaluator loads the enabled event triggers of that location and workflow type and puts every trigger into one of three groups (`automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L73-L106`):

| Group | Rule | What happens | Evidence (same file) |
|---|---|---|---|
| Instant | Delay unit is minutes and delay amount is 0, and the trigger is not held for quiet hours | Published at once | `L108-L131`, `L230-L235` |
| Delayed | Delay amount above 0 | Stored in `event_actions` with an execution time of now plus the delay in minutes. **No quiet-hours check** | `L133-L158` |
| Held for quiet hours | Instant, the trigger setting `skip_quiet_hours` is true, and it is now quiet hours at the location | Stored in `event_actions` for the next sending time | `L160-L192`, `L257-L260` |

### The quiet-hours rule

| Aspect | Rule | Evidence |
|---|---|---|
| Quiet hours | Before 09:00 or after 20:00 in the location's time zone. The two times are fixed in code | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L237-L244` |
| Next sending time | 09:00 on the same local day plus a random 0 to 120 minutes; if that moment has passed, the same time on the next day | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L246-L255` |
| Who is covered | Only instant event triggers whose target settings contain `skip_quiet_hours: true` | `automations/triggers/src/main/java/com/glofox/automations/triggers/domain/entities/configurations/target_configuration/TargetSettings.java:L19`, `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L257-L260` |
| Payment-failed triggers | Must be instant and must set the flag to true | `automations/triggers/src/main/java/com/glofox/automations/triggers/application/common/validation/commands/targets/payment/PaymentFailedTargetValidator.java:L45-L51` |
| Member-transfer triggers | Must not set the flag to true | `automations/triggers/src/main/java/com/glofox/automations/triggers/application/common/validation/commands/targets/member_transfer/MemberTransferTargetValidator.java:L46-L53` |

The name is easy to misread: `skip_quiet_hours: true` means "do not send during quiet hours".

**What quiet hours do not cover.** Scheduled workflow triggers, delayed event triggers, campaigns, staff sends, transactional mail and everything that reaches `communications` by another route. A keyword search for quiet-hours wording across all five repositories finds it in `automations` only. The search was repeated on 18 December in `users`, `auth-v2`, `member-aggregate`, `notifier-pusher` and the login package of `glofox`, with no hits. The rule is channel-independent: it holds the trigger, whichever channel the action uses.

Held and delayed actions are picked up by a scheduler that runs every minute, selects unprocessed actions whose execution time has passed and republishes them (`automations/interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/actions/EventActionsExecutionScheduler.java:L33-L54`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/event_triggers/jpa/JpaEventActionRepository.java:L10`, `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/initiate/InitiateActionCommandHandler.java:L31-L48`). They then follow the instant path: `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/RouteInstantActionEventCommandHandler.java:L161-L187`.

## E. Campaigns and enterprise campaigns

| Step | What happens | Evidence |
|---|---|---|
| Start | Starting a campaign marks each of its messages as sent, marks the campaign started and publishes one event per campaign message. A campaign cannot be started while one of its messages is scheduled in the future | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/campaigns/StartCampaignCommandHandler.java:L55-L97`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/campaigns/StartCampaignCommandHandler.java:L122-L132` |
| Scheduled messages | A cron every 2 minutes selects campaign messages whose scheduled time has passed and that are neither sent nor deleted | `automations/interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/campaigns/CampaignMessageExecutionScheduler.java:L34-L58`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/campaign_messages/jpa/JpaCampaignMessageRepository.java:L15` |
| Audience | The campaign message names an audience. Its members are fetched from `member-aggregate`, and one action event per member is published | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/campaigns/ExecuteCampaignMessageCommandHandler.java:L56-L66` |
| Send | The action executor is chosen by channel, exactly as for workflows | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteCampaignActionCommandHandler.java:L76-L91` |
| Enterprise fan-out | An enterprise campaign publishes one event per targeted location. For each, a normal campaign is created in that location and started. A location whose copy has already started is skipped | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/enterprise_campaigns/StartEnterpriseCampaignCommandHandler.java:L37-L61`, `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/EnterpriseCampaignEventListener.java:L88-L112`, `automations/workflows/src/main/java/com/glofox/automations/campaigns/application/commands/create/CreateCampaignOrchestrator.java:L29-L63` |

No size limit is applied to a campaign audience in the code read; the limit in section G belongs to workflow triggers only.

## F. Audience selection through `member-aggregate`

`automations` does not hold membership data. Twelve of its target finders (found by searching for uses of the client) and every campaign ask a separate `member-aggregate` HTTP service.

| Aspect | Finding | Evidence |
|---|---|---|
| Client | REST client with its own host and token from configuration; the token is sent in a request header | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiMemberAggregateClient.java:L45-L58`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiMemberAggregateClient.java:L281-L287`, `automations/src/main/resources/application.properties:L141-L143` |
| Routes used | Users of a location, optionally filtered by audience ID; cart abandonment; specific plans | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiMemberAggregateClient.java:L38-L43` |
| Paging | 500 per page, repeated until the reported total is reached. The whole audience is held in memory | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiMemberAggregateClient.java:L194-L207` |
| Campaign audiences | Resolved by audience ID only | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/CampaignTargetConnector.java:L21-L24`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/memberships/MemberAggregateRepository.java:L23-L31` |

**What `member-aggregate` does with the request (read on 18 December 2026).**

| Aspect | Finding | Evidence |
|---|---|---|
| What an audience is | A saved set of filters in the `audiences` service, per location or a shared default. About 60 filter fields; none of them is a consent field | `member-aggregate/cmd/audiences/domain/audience_response.go:L3-L18`, `member-aggregate/cmd/audiences/domain/audience_response.go:L25-L89` |
| Resolving | The audience's filters are fetched, merged with the request, and run as one query | `member-aggregate/cmd/member-aggregate/usecase/users_finder.go:L45-L75` |
| Where the data comes from | A copy of member data, queried through an analytics query engine, not the Core database. The service only reads | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L1414-L1445`, `member-aggregate/cmd/member-aggregate/config/trino.go:L3-L17` |
| Who is returned | Members whose origin location is the requested one and who are active, with name, phone, email, device identifier and three marketing consent flags | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L167-L197`, `member-aggregate/cmd/member-aggregate/domain/user_response.go:L21-L43` |
| Paging on its side | Each page is a new query with an offset and a limit, ordered by member identifier | `member-aggregate/cmd/member-aggregate/repository/user_repository.go:L88-L110` |
| Limits on the query engine in production | No retry, a 30-second query lifetime, a 60-second client timeout | `member-aggregate/.circleci/deployment-config/member-aggregate/platform.tfvars:L51-L53` |

Three consequences for a campaign. The audience does not filter on consent; consent is applied later, by the pre-check in `automations` and again in `communications`. The list comes from a copy whose age is unknown, so a member who just joined may be missing and a member who just became inactive may still be listed. And because each page is a separate query against data that can change, a long audience read while the copy is being updated is not guaranteed to be one consistent snapshot. The last point is read from the paging code and was not tested.

How the copy is filled is not in the analysed repositories. See [17](17-unknowns-and-gaps.md), gaps §19 and §20.

## G. Size limit on workflow triggers

After duplicates are removed, the number of recipients is compared with a fixed limit for the trigger's target type. Above the limit, the run throws an error and nobody is messaged (`automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/TargetLimitManager.java:L18-L27`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/WorkflowTargetConnector.java:L50`).

The limits are platform-wide values in the application properties, between 200 and 650 recipients per run depending on target type: `automations/src/main/resources/application.properties:L43-L64`. They are not per location and cannot be changed by a customer.

Nothing treats the error as final. It goes back to the queue like any other failure (section I).

## H. Protection against messaging the same person twice

There are three guards. All use a record that is written **after** a send was requested.

| Where | Rule | Evidence |
|---|---|---|
| When a workflow trigger builds its list | Recipients with an existing execution record for this trigger are removed | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/removers/BaseDuplicateTargetRemover.java:L29-L33`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/removers/DefaultDuplicateTargetRemover.java:L22-L44` |
| Just before each workflow or event-trigger action | The action is skipped if a record exists for this trigger and recipient | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L60-L71`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/event_based/ExecuteEventBasedActionCommandHandler.java:L63-L74` |
| Just before each campaign action | The action is skipped if a record exists for this campaign message and recipient | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteCampaignActionCommandHandler.java:L60-L73`, `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteCampaignActionCommandHandler.java:L146-L152` |

How far back a record counts depends on the target type:

| Target type | A recipient is not messaged again by the same trigger… | Evidence |
|---|---|---|
| Default (most types) | within 24 hours | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/TriggerTargetExecutionQueryBuilder.java:L61-L83` |
| Booking and appointment start | for the same booking | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/TriggerTargetExecutionQueryBuilder.java:L111-L134` |
| Visit milestone by time | since the first day of the current month at the location | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/TriggerTargetExecutionQueryBuilder.java:L85-L109` |
| Total-visits milestones, first attendance, first booking, first no-show | ever (single-recipient check only) | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/TriggerTargetExecutionQueryBuilder.java:L46-L59`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/TriggerTargetExecutionQueryBuilder.java:L136-L142` |
| Payment failed | for the same invoice | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/TriggerTargetExecutionQueryBuilder.java:L144-L152` |
| Campaign message | ever | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/CampaignMessageTargetExecutionRepositoryImpl.java:L25-L30` |

Event triggers use the same windows on their own collection: `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/EventTriggerTargetExecutionQueryBuilder.java:L50-L67`.

The records live in three collections: `trigger_target_executions`, `event_trigger_target_executions` and `campaign_message_target_executions` (`automations/executors/src/main/java/com/glofox/automations/executors/domain/TriggerTargetExecution.java:L13`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/EventTriggerTargetExecution.java:L12`, `automations/executors/src/main/java/com/glofox/automations/executors/domain/CampaignMessageTargetExecution.java:L12`).

**Limits of these guards.**

- They are a check followed by an action, not a lock. Two deliveries of the same action handled at the same moment can both pass.
- The record is written only when the executor reports that it executed. If writing the record fails, the error is logged and swallowed, with the comment that the message was already sent; a later delivery would then find no record: `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L95-L105`.
- They work per trigger or per campaign message. Nothing limits how many different triggers or campaigns may message one person in a day.
- They stop `automations` from requesting a message twice. They do not stop `communications` from sending one command twice after a queue redelivery ([12](12-reliability-and-error-handling.md)).

## I. Failures, retries and dead-letter handling

| Aspect | Finding | Evidence |
|---|---|---|
| Failure in a listener | Logged, then rethrown so that the queue delivers the message again | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/BaseEventListener.java:L143-L152` |
| Dead-letter queue | A local-development script creates a dead-letter queue for the triggers queue and states that its name and its limit of two receives mirror the deployed set-up. The deployed definition was read on 18 December and confirms it: every `automations` queue allows two receives and has a dead-letter queue | `automations/docker/localstack/automations.sh:L9-L33`, `gf-app-infra/modules.tf:L1518-L1649`, `gf-app-infra/modules/sqs/variables.tf:L47-L63` |
| Visibility timeout (18 Dec) | Set per queue in the infrastructure: 120 seconds for actions, campaign actions, instant actions and event triggers; 300 seconds for triggers and three others; 600 seconds for campaign messages. This is how long a failed event stays hidden before its second delivery, unless the listener changes it, which was not checked | [24](24-messaging-infrastructure-and-alerting.md), section E.1 |
| Alarms (18 Dec) | All ten queues and their dead-letter queues have alarms in production, reported to an automations channel. The switch for them is off by default and not set for staging | `gf-cloudwatch-alarms/modules.tf:L1458-L1827`, `gf-cloudwatch-alarms/variables.tf:L109-L113` |
| Validity window on events | Trigger events carry a policy, an optional "valid until" time and a classification key as message attributes. Most date-based triggers are valid until the end of the location's local day | `automations/triggers/src/main/java/com/glofox/automations/triggers/domain/entities/TemporalValidityResolver.java:L17-L55`, `automations/common/src/main/java/com/glofox/automations/common/events/internal/EventMessageAttributes.java:L35-L48` |
| Triage tool | A command-line tool in the repository reads those attributes from a dead-letter queue and classifies each message as expired, still valid or manual. Its default is a dry run; expired messages are quarantined to a local file, and redrive needs an interactive confirmation | `automations/scripts/dlq-triage/README.md:L1-L66` |
| Who reads the validity window | Only the triage tool. A search for the attribute names finds no consumer in `automations` that rejects an expired event | Search result, 17 December 2026 |
| Kill switches | A stored configuration entry can make campaigns unavailable, and another can make chosen workflow types unavailable; both are checked before any work starts | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/campaigns/StartCampaignCommandHandler.java:L115-L120`, `automations/workflows/src/main/java/com/glofox/automations/campaign_messages/application/queries/GetCampaignMessagesDueForExecutionQueryHandler.java:L34-L49`, `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L206-L228` |

## J. Observations

| Observation | Evidence |
|---|---|
| Whole event payloads are written to the log at information level by the listeners, and event bodies are added to trace fields by the publisher. What personal data they hold depends on the event | `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/EventBasedTriggerEventListener.java:L62`, `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/BaseEventListener.java:L109`, `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/events/SQSPublisher.java:L153-L156` |
| An event action is published before it is marked processed. If the save fails, the next minute's run publishes it again and the guard in section H is what prevents a second message | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/initiate/InitiateActionCommandHandler.java:L37-L45` |
| A trigger that exceeds its size limit keeps failing on every redelivery until the queue gives up, which the queue definition read on 18 December puts at the second receive, because the limit error is not handled separately | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/TargetLimitManager.java:L21-L26`, `automations/interfaces/events/src/main/java/com/glofox/automations/interfaces/events/TriggerEventListener.java:L85-L86` |
| Quiet hours are two fixed times in code, not a setting of the location | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L241-L242` |

## K. What was not read

| Area | Status |
|---|---|
| How a trigger's next execution date is calculated, and the individual target finders | Not read in detail |
| Workflow and trigger creation, validation and the workflow catalogue | Only the two validators cited above |
| The `member-aggregate` service | Read on 18 December 2026: section F and [27](27-users-auth-and-audience-services.md), section D. The pipeline that fills its member copy is still not in the analysed repositories |
| Deployed queue definitions for the `automations` queues | Read on 18 December 2026: section I and [24](24-messaging-infrastructure-and-alerting.md), section E.1 |
| A tenth queue | The infrastructure defines ten queues for `automations`; the service configuration names nine. The tenth, `automations-execute-catalogue-workflow`, is fed by one event on a commands topic. No reference to it was found in the `automations` repository at the analysed commit (keyword search), so what consumes it is unknown |
| The task action (creating a staff task instead of a message) | Read in the second pass of 18 December 2026: section B.1 and [29](29-in-app-deep-dive.md), section B.4. The task-management service that receives the task is not in the analysed repositories |

## L. Key functions

| # | File | Function | Purpose |
|---|---|---|---|
| 1 | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L73-L106` | `handleCommand` | Sorts event triggers into instant, delayed and held |
| 2 | `automations/triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java:L237-L244` | `isWithinQuietHours` | The quiet-hours test |
| 3 | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/WorkflowTargetConnector.java:L33-L53` | `getTargetsByTrigger` | Recipient list, duplicate removal, size limit |
| 4 | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java:L54-L114` | `handleCommand` | Guard, execute, record |
| 5 | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/campaigns/ExecuteCampaignMessageCommandHandler.java:L40-L73` | `handleCommand` | Audience to one action per recipient |
| 6 | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/TriggerTargetExecutionQueryBuilder.java:L46-L59` | `buildQueryForTargetType` | Which earlier sends count as duplicates |
