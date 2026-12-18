# 19 — Evidence index

A central list of the findings that matter most, each tied to one primary source. The deep dives carry many more references; this index is the short list to check first.

*Extended on 18 December 2026 with the records for the repositories added that day: infrastructure, gateways, the older SMS path and `notifier-pusher`, the mailing-list link, the users and auth services, audiences, the GymSales side of WhatsApp and the Core API group push. Ten earlier records were updated where an added repository answered their stated limitation.*

*Extended again on 18 December 2026, in a second pass, with 23 records for in-app, chat, voice, video and form-related communication. They have the prefix J and are discussed in the deep dives [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md), one for each of those areas.*

## How to read an entry

Each record uses the same nine fields.

| Field | Meaning |
|---|---|
| Finding | The statement being supported |
| Explanation | What the source shows |
| Repository | One of the analysed repositories |
| File | Path inside that repository |
| Function/Class | The symbol to look for |
| Line Reference | Lines at the pinned commit (see the [README](README.md)) |
| Evidence Type | Direct code implementation, Configuration, Automated test, Infrastructure definition, Documentation, or Meeting transcript |
| Confidence | CONFIRMED, PARTIALLY VERIFIED, CONTEXT ONLY or NOT FOUND |
| Limitations | What this source does not prove |

To open a source: join Repository and File under the `glofoxinc/` folder and go to the line range. Records whose repository is `gymsales` are in the separate `gymsales` clone, which belongs to another product.

## Summary

192 records.

| Confidence | Records |
|---|---|
| CONFIRMED | 173 |
| PARTIALLY VERIFIED | 9 |
| CONTEXT ONLY | 5 |
| NOT FOUND | 5 |

| Evidence type | Records |
|---|---|
| Direct code implementation | 158 |
| Configuration | 5 |
| Automated test | 1 |
| Infrastructure definition | 20 |
| Documentation | 2 |
| Meeting transcript | 6 |

## Quick index

| ID | Area | Finding | Confidence | Discussed in |
|---|---|---|---|---|
| A-01 | Architecture | Every send runs through an SQS consumer in `communications` | CONFIRMED | [02](02-overall-architecture.md) |
| A-02 | Architecture | Queue names and event names come from a generated contract library | CONFIRMED | [15](15-cross-repository-dependencies.md) |
| A-03 | Architecture | The API and all consumers are one binary; consumers start when a runtime flag is on | CONFIRMED | [02](02-overall-architecture.md) |
| A-04 | Architecture | The API deployment also has consumers enabled in the platform environment | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| A-05 | Architecture | `communications` opens three MongoDB databases, including the monolith's | CONFIRMED | [11](11-data-storage-and-models.md) |
| A-06 | Architecture | Staff send endpoints publish commands; they do not call a provider | CONFIRMED | [03](03-sms-deep-dive.md) |
| S-01 | SMS | One function orchestrates an SMS send | CONFIRMED | [03](03-sms-deep-dive.md) |
| S-02 | SMS | Credits are debited with an atomic conditional update | CONFIRMED | [03](03-sms-deep-dive.md) |
| S-03 | SMS | The Twilio sender is chosen from the location's configuration | CONFIRMED | [09](09-provider-integrations.md) |
| S-04 | SMS | An SMS can be sent twice after a late failure | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| S-05 | SMS | Twilio signature validation is enforced only when the environment is named `platform` | CONFIRMED | [14](14-security-and-compliance.md) |
| S-06 | SMS | Reply keywords change SMS consent | CONFIRMED | [08](08-communication-preferences.md) |
| S-07 | SMS | Provisioning creates a Twilio sub-account and messaging services per location | CONFIRMED | [03](03-sms-deep-dive.md) |
| S-08 | SMS | Horus has a second SMS send path that publishes an event instead of calling Twilio | PARTIALLY VERIFIED | [03](03-sms-deep-dive.md) |
| S-09 | SMS | Desk carries its own Twilio client | CONFIRMED | [09](09-provider-integrations.md) |
| S-10 | SMS | One corporate group's shared Twilio set-up is written into code | CONFIRMED | [10](10-tenant-configuration.md) |
| S-11 | SMS | Horus refunds credits when a caller reports a failed message | CONFIRMED | [03](03-sms-deep-dive.md) |
| M-01 | Email | One handler orchestrates an email send | CONFIRMED | [04](04-email-deep-dive.md) |
| M-02 | Email | Email consent is read from the Core API member record | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| M-03 | Email | The SendGrid sub-user is chosen by environment, sender type and corporate ID | CONFIRMED | [04](04-email-deep-dive.md) |
| M-04 | Email | SendGrid is called with a plain HTTPS request and no retry | CONFIRMED | [09](09-provider-integrations.md) |
| M-05 | Email | The email send API returns success even when a command could not be published | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| M-06 | Email | Delivery events are processed only for campaign email in the same environment | CONFIRMED | [04](04-email-deep-dive.md) |
| M-07 | Email | SendGrid event batches are verified against several public keys | CONFIRMED | [14](14-security-and-compliance.md) |
| M-08 | Email | The reports service stores events once per event ID | CONFIRMED | [04](04-email-deep-dive.md) |
| M-09 | Email | The Core API falls back to direct SMTP when publishing fails | CONFIRMED | [04](04-email-deep-dive.md) |
| M-10 | Email | Custom sending domains are constants in source | CONFIRMED | [10](10-tenant-configuration.md) |
| M-11 | Email | Unsubscribe headers are added only to marketing email | CONFIRMED | [08](08-communication-preferences.md) |
| P-01 | Push | `communications` decides push eligibility and emits an event | CONFIRMED | [05](05-push-notifications-deep-dive.md) |
| P-02 | Push | Marketing push needs either of two flags | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| P-03 | Push | A separate service delivers to FCM and APNs | CONFIRMED | [05](05-push-notifications-deep-dive.md) |
| P-04 | Push | The platform is inferred from token length | CONFIRMED | [05](05-push-notifications-deep-dive.md) |
| P-05 | Push | Provider errors are logged and not retried | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| P-06 | Push | The whole push event is written to the log | CONFIRMED | [14](14-security-and-compliance.md) |
| P-07 | Push | The delivery-log route has no authentication middleware | CONFIRMED | [14](14-security-and-compliance.md) |
| P-08 | Push | Device registration only publishes an event | PARTIALLY VERIFIED | [05](05-push-notifications-deep-dive.md) |
| P-09 | Push | The APNs certificate is chosen by namespace, then by bundle | CONFIRMED | [05](05-push-notifications-deep-dive.md) |
| P-10 | Push | The Core API group message applies the same consent rule and the same bypass flag as the newer handler | CONFIRMED | [05](05-push-notifications-deep-dive.md) |
| P-11 | Push | A batch that fails to publish in the Core API push sender is logged and not retried | CONFIRMED | [05](05-push-notifications-deep-dive.md) |
| W-01 | WhatsApp | WhatsApp is sent through the GymSales HTTP API | CONFIRMED | [06](06-whatsapp-deep-dive.md) |
| W-02 | WhatsApp | One function orchestrates a WhatsApp send with soft skips | CONFIRMED | [06](06-whatsapp-deep-dive.md) |
| W-03 | WhatsApp | A monthly allowance is reserved before each send | CONFIRMED | [06](06-whatsapp-deep-dive.md) |
| W-04 | WhatsApp | The idempotency key is new for each handler run | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| W-05 | WhatsApp | The session window is reported by Glofox, not enforced by it | CONFIRMED | [06](06-whatsapp-deep-dive.md) |
| W-06 | WhatsApp | The inbound webhook is verified with an HMAC and a freshness window | CONFIRMED | [14](14-security-and-compliance.md) |
| W-07 | WhatsApp | No code writes allowance records | CONFIRMED | [10](10-tenant-configuration.md) |
| C-01 | Consent | Consent is modelled as channel by purpose | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-02 | Consent | A default schema applies when a location has none | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-03 | Consent | The schema for a new location is chosen by country in code | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-04 | Consent | Send-time rules differ with and without a schema, and for SMS | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-05 | Consent | The two consent stores are merged with the Core API value taking priority | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-06 | Consent | Nothing is stored in `communications` for locations on the default schema | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-07 | Consent | The requester rule in `communications` runs only when a request is flagged for it | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-07b | Consent | Only tests set the permission-validation flag to true | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-08 | Consent | The Core API resolves consent through `communications` before storing its own flag | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-09 | Consent | A failed consent update is swallowed in the Core API | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| C-10 | Consent | The older consent format trusts a request header to identify provider callbacks | CONFIRMED | [14](14-security-and-compliance.md) |
| C-11 | Consent | `automations` refuses to send when the consent check fails | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| C-12 | Consent | A schema change triggers a bulk job over the location's members | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| F-01 | Preferences | An unsubscribe link shows a confirmation page only when a flag is on or unreadable | CONFIRMED | [08](08-communication-preferences.md) |
| F-02 | Preferences | The unsubscribe signature covers only the user ID | CONFIRMED | [14](14-security-and-compliance.md) |
| F-03 | Preferences | The `automations` unsubscribe link acts on GET | CONFIRMED | [08](08-communication-preferences.md) |
| F-04 | Preferences | The older Core API Twilio webhook is authorised by a query-string secret | CONFIRMED | [08](08-communication-preferences.md) |
| T-01 | Tenancy | Public APIs check the location in the request against the caller's token | CONFIRMED | [10](10-tenant-configuration.md) |
| T-02 | Tenancy | Eight feature flags change communication behaviour per location | CONFIRMED | [10](10-tenant-configuration.md) |
| T-03 | Tenancy | Mixed SMS senders are limited to named corporate groups | CONFIRMED | [10](10-tenant-configuration.md) |
| T-04 | Tenancy | Server-level JWT verification is off in the platform environment | CONFIRMED | [14](14-security-and-compliance.md) |
| D-01 | Data | Each SMS attempt is stored with recipient phone and message body | CONFIRMED | [11](11-data-storage-and-models.md) |
| D-02 | Data | The Twilio sub-account auth token is stored with the location's SMS configuration | CONFIRMED | [14](14-security-and-compliance.md) |
| D-03 | Data | Email events are stored in two MySQL tables | CONFIRMED | [11](11-data-storage-and-models.md) |
| D-04 | Data | Personal data in email context is decrypted before storage | CONFIRMED | [14](14-security-and-compliance.md) |
| D-05 | Data | The push feed is said to expire after 14 days | PARTIALLY VERIFIED | [11](11-data-storage-and-models.md) |
| D-06 | Data | Consent history records IP addresses, actor and source | CONFIRMED | [11](11-data-storage-and-models.md) |
| R-01 | Reliability | A handler error returns the command to the queue; success deletes it | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| R-02 | Reliability | Consumers read ten messages with a 120-second visibility, and use the same value after a failure | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| R-03 | Reliability | A queue allows two receives by default; the next failure moves the message to a dead-letter queue | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| R-04 | Reliability | The push consumer changes visibility only for a typed retryable error | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| R-05 | Reliability | A priority email consumer exists; no publisher of priority email was found | PARTIALLY VERIFIED | [17](17-unknowns-and-gaps.md) |
| X-01 | Security | Internal routes share one API key | CONFIRMED | [14](14-security-and-compliance.md) |
| X-02 | Security | Recipient phone and message text are attached to traces | CONFIRMED | [14](14-security-and-compliance.md) |
| X-03 | Security | A staff record is dumped to the log | CONFIRMED | [14](14-security-and-compliance.md) |
| X-04 | Security | The push event carries an auth key that the consumer never checks | CONFIRMED | [14](14-security-and-compliance.md) |
| X-05 | Security | Provider account identifiers are present in source | CONFIRMED | [14](14-security-and-compliance.md) |
| K-01 | Cross-repository | `automations` publishes commands with event names it defines itself | CONFIRMED | [15](15-cross-repository-dependencies.md) |
| K-02 | Cross-repository | The Core API calls internal `communications` routes | CONFIRMED | [15](15-cross-repository-dependencies.md) |
| K-03 | Cross-repository | Horus calls internal `communications` routes | CONFIRMED | [15](15-cross-repository-dependencies.md) |
| K-04 | Cross-repository | Desk proxies SMS configuration requests to `communications` | CONFIRMED | [15](15-cross-repository-dependencies.md) |
| K-05 | Cross-repository | A `notifier-pusher` service consumes many platform events | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| K-06 | Cross-repository | One GitHub team owns the `communications` repository | CONFIRMED | [17](17-unknowns-and-gaps.md) |
| O-01 | Other capabilities | In-app announcements are served by `communications` from the monolith's collection | CONFIRMED | [22](22-announcements-and-supporting-capabilities.md) |
| O-02 | Other capabilities | Content moderation is an internal route backed by Azure OpenAI | CONFIRMED | [22](22-announcements-and-supporting-capabilities.md) |
| L-01 | Templates | Transactional email templates have defaults and per-location overrides | CONFIRMED | [20](20-communication-templates-deep-dive.md) |
| L-02 | Templates | Automation email templates are stored by `automations` | CONFIRMED | [20](20-communication-templates-deep-dive.md) |
| L-03 | Templates | `automations` and `communications` keep separate token lists | CONFIRMED | [20](20-communication-templates-deep-dive.md) |
| U-01 | Automation decisions | Quiet hours exist for instant event triggers in `automations` | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-02 | Automation decisions | A held trigger is stored and run the next morning | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-03 | Automation decisions | Payment-failed triggers must use quiet hours | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-04 | Automation decisions | A workflow action is skipped when the trigger already messaged the recipient | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-05 | Automation decisions | A campaign action is skipped when the campaign message already reached the recipient | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-06 | Automation decisions | How far back an earlier send counts depends on the target type | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-07 | Automation decisions | The execution record is written after the send, and a failure to write it is swallowed | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-08 | Automation decisions | A workflow trigger run is cancelled above a recipient limit | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-09 | Automation decisions | Recipient limits are platform-wide settings | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-10 | Automation decisions | Campaign audiences come from the `member-aggregate` service | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-11 | Automation decisions | `member-aggregate` is called over HTTP, filtered by audience ID | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-12 | Automation decisions | An enterprise campaign becomes one campaign per location | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-13 | Automation decisions | Scheduled campaign messages are picked up every two minutes | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-14 | Automation decisions | A failing listener rethrows so that the queue delivers the message again | CONFIRMED | [23](23-automations-send-decisions.md) |
| U-15 | Automation decisions | A dead-letter-queue triage tool exists in `automations` | PARTIALLY VERIFIED | [23](23-automations-send-decisions.md) |
| V-01 | Core API transactional | The Core API registers listeners that send transactional mail on business events | CONFIRMED | [04](04-email-deep-dive.md) |
| V-02 | Core API transactional | The Core API has 22 transactional message identifiers | CONFIRMED | [04](04-email-deep-dive.md) |
| V-03 | Core API transactional | Password-reset mail is started by the Core API and sent as system mail | CONFIRMED | [04](04-email-deep-dive.md) |
| V-04 | Core API transactional | Core API transactional mail is rendered in the location's language | CONFIRMED | [20](20-communication-templates-deep-dive.md) |
| V-05 | Core API transactional | Bank-account notices go to the location's administrators | CONFIRMED | [04](04-email-deep-dive.md) |
| I-01 | Infrastructure | Each `communications` queue is subscribed to a topic with a filter on the event name | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| I-02 | Infrastructure | A dead-letter queue is created for every queue and keeps messages for 14 days | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| I-03 | Infrastructure | The priority email queue accepts only commands whose attribute `message_group` is `high-priority` | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| I-04 | Infrastructure | The priority email queue is created in production | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| I-05 | Infrastructure | Production sends a copy of topic messages to an HTTP endpoint through a delivery stream | PARTIALLY VERIFIED | [24](24-messaging-infrastructure-and-alerting.md) |
| I-06 | Infrastructure | The attachment bucket expires every object after seven days | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| I-07 | Infrastructure | The reporting database has storage encryption switched on and is not publicly reachable | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| I-08 | Infrastructure | A queue alarm fires on the age of the oldest message | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| I-09 | Infrastructure | Alarms for the WhatsApp, email-to-address and new-member queues | NOT FOUND | [24](24-messaging-infrastructure-and-alerting.md) |
| G-01 | Gateways | The public gateway forwards `/communications/v1` and `/communications/v2` to the service | CONFIRMED | [25](25-gateway-routing-and-exposure.md) |
| G-02 | Gateways | The routing gateways check only a header that proves the call came through the front door | CONFIRMED | [25](25-gateway-routing-and-exposure.md) |
| G-03 | Gateways | In production the member consent path and the webhook path go to the Core API | CONFIRMED | [25](25-gateway-routing-and-exposure.md) |
| G-04 | Gateways | In production the transactional template paths go to the Core API | CONFIRMED | [25](25-gateway-routing-and-exposure.md) |
| G-05 | Gateways | In production the staff group-push path goes to the Core API | CONFIRMED | [25](25-gateway-routing-and-exposure.md) |
| G-06 | Gateways | In production the registration path goes to the Core API | CONFIRMED | [25](25-gateway-routing-and-exposure.md) |
| H-01 | Older SMS path and notifier-pusher | `notifier-pusher` is one code base started as several runtimes | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| H-02 | Older SMS path and notifier-pusher | The Twilio runtime sends the SMS of the Horus path through Twilio Notify | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| H-03 | Older SMS path and notifier-pusher | The Twilio task reads the location's SMS configuration from an internal `communications` route | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| H-04 | Older SMS path and notifier-pusher | A failed Twilio call on this path is reported to Horus and not retried | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| H-05 | Older SMS path and notifier-pusher | The internal SMS configuration answer includes the location's Twilio auth token | CONFIRMED | [14](14-security-and-compliance.md) |
| H-06 | Older SMS path and notifier-pusher | Triage re-publishes an event once per integration, with the integration name as a label | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| H-07 | Older SMS path and notifier-pusher | The push event is only forwarded to partner webhooks; no task sends a push | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| H-08 | Older SMS path and notifier-pusher | Member records are posted to GymSales on member, membership and consent events | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| H-09 | Older SMS path and notifier-pusher | Two containers of the Twilio runtime are configured for production | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| Z-01 | Mailing-list link | `notifier-pusher` registers a webhook for subscribe and unsubscribe events at the mailing-list provider | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| Z-02 | Mailing-list link | The Core API webhook sets a member's email consent from the provider's event | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| Z-03 | Mailing-list link | The webhook accepts a signature, or a shared secret in the address when the list has no signing secret | CONFIRMED | [14](14-security-and-compliance.md) |
| Z-04 | Mailing-list link | A bulk sync can write email consent from the list's status | CONFIRMED | [26](26-notifier-pusher-and-horus-sms.md) |
| B-01 | Users and auth services | The `users` consumer stores one device per member and the newest registration wins | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| B-02 | Users and auth services | `users` requests the password-reset email as a template-by-identifier command | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| B-03 | Users and auth services | At most ten password-reset requests per member in 24 hours | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| B-04 | Users and auth services | Registration in `users` saves the member even when the consent sync to `communications` fails | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| B-05 | Users and auth services | `users` publishes `NEW_MEMBER_ADDED`, and a failed publish is only logged | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| B-06 | Users and auth services | `auth-v2` publishes sign-in codes with a high-priority attribute | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| B-07 | Users and auth services | The sign-in code email is built inside `auth-v2`, outside the template system | CONFIRMED | [20](20-communication-templates-deep-dive.md) |
| Q-01 | Audiences | An audience is a saved set of filters and has no consent field | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| Q-02 | Audiences | `member-aggregate` resolves an audience by fetching its filters and running one query | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| Q-03 | Audiences | The audience query runs through an analytics query engine against a copy of member data | CONFIRMED | [27](27-users-auth-and-audience-services.md) |
| Q-04 | Audiences | The reachable count treats a missing consent record as consent | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| Q-05 | Audiences | Each page of an audience is a separate query with an offset and a limit | CONFIRMED | [23](23-automations-send-decisions.md) |
| Y-01 | GymSales side of WhatsApp | The partner API that Glofox calls is protected by a bearer token | CONFIRMED | [28](28-gymsales-side-of-whatsapp.md) |
| Y-02 | GymSales side of WhatsApp | GymSales sends WhatsApp messages through Twilio | CONFIRMED | [28](28-gymsales-side-of-whatsapp.md) |
| Y-03 | GymSales side of WhatsApp | Free text is rejected unless the recipient wrote in the last 24 hours | CONFIRMED | [28](28-gymsales-side-of-whatsapp.md) |
| Y-04 | GymSales side of WhatsApp | GymSales sends a consent notice before the first message to a recipient | CONFIRMED | [28](28-gymsales-side-of-whatsapp.md) |
| Y-05 | GymSales side of WhatsApp | Template approval is a field that an administrator sets | CONFIRMED | [28](28-gymsales-side-of-whatsapp.md) |
| Y-06 | GymSales side of WhatsApp | Twilio callbacks are accepted without a signature check | CONFIRMED | [14](14-security-and-compliance.md) |
| Y-07 | GymSales side of WhatsApp | A delivery status is offered to Glofox only behind a per-company switch | CONFIRMED | [28](28-gymsales-side-of-whatsapp.md) |
| Y-08 | GymSales side of WhatsApp | A route in `communications` that receives a GymSales delivery status | NOT FOUND | [28](28-gymsales-side-of-whatsapp.md) |
| Y-09 | GymSales side of WhatsApp | WhatsApp message text is stored in a GymSales table | CONFIRMED | [28](28-gymsales-side-of-whatsapp.md) |
| J-01 | In-app | The Core API serves the member's notification list and leaves out marketing entries for a member who has not opted in | CONFIRMED | [29](29-in-app-deep-dive.md) |
| J-02 | In-app | An automation action can create a task for staff instead of sending a message | CONFIRMED | [29](29-in-app-deep-dive.md) |
| J-03 | In-app | The task is posted to a task-management service whose code was not provided | PARTIALLY VERIFIED | [29](29-in-app-deep-dive.md) |
| J-04 | Chat | The support-tool sync in `notifier-pusher` sends staff and skips members | CONFIRMED | [30](30-chat-deep-dive.md) |
| J-05 | Chat | A live chat, chat widget, chat between members or chatbot | NOT FOUND | [30](30-chat-deep-dive.md) |
| J-06 | Voice | Staff can record a phone call on a lead: two of fifteen interaction types are calls | CONFIRMED | [31](31-voice-deep-dive.md) |
| J-07 | Voice | Code that places, receives, records or measures a phone call | NOT FOUND | [31](31-voice-deep-dive.md) |
| J-08 | Video | A booking for an online class gets a confirmation template that carries a join link | CONFIRMED | [32](32-video-deep-dive.md) |
| J-09 | Video | The join link is protected by a hash that has no expiry and no random part | CONFIRMED | [14](14-security-and-compliance.md) |
| J-10 | Video | A live class link service exists as a topic, a queue, a function and a gateway | PARTIALLY VERIFIED | [32](32-video-deep-dive.md) |
| J-21 | Video | A video on an announcement must be a YouTube address | CONFIRMED | [22](22-announcements-and-supporting-capabilities.md) |
| J-23 | Video | A debug log line writes the text that is hashed for a join link, shared secret included | CONFIRMED | [14](14-security-and-compliance.md) |
| J-11 | Forms | The agreements service sends a document at the provider with the provider's own emails switched off | CONFIRMED | [33](33-forms-deep-dive.md) |
| J-12 | Forms | The provider email setting is false in the production stage file | CONFIRMED | [33](33-forms-deep-dive.md) |
| J-13 | Forms | The link in a signature email is a public redirect with identifiers and no token | CONFIRMED | [14](14-security-and-compliance.md) |
| J-14 | Forms | Provider webhooks are verified by the agreements service, after an unverified listener has queued them | CONFIRMED | [33](33-forms-deep-dive.md) |
| J-15 | Forms | A child's signature request is emailed to the parent when a flag is on for the location | CONFIRMED | [33](33-forms-deep-dive.md) |
| J-16 | Forms | A location keeps a wording for SMS marketing consent as one of its terms texts | CONFIRMED | [07](07-consent-management-deep-dive.md) |
| J-17 | Forms | A location's registration questions are a free list on the location record | CONFIRMED | [33](33-forms-deep-dive.md) |
| J-18 | Forms | The bot check for forms is a separate route that no form route requires | PARTIALLY VERIFIED | [14](14-security-and-compliance.md) |
| J-19 | Forms | A cancellation request produces an email with the location in copy | CONFIRMED | [33](33-forms-deep-dive.md) |
| J-20 | Forms | The publisher of the two cancellation-request commands | NOT FOUND | [33](33-forms-deep-dive.md) |
| J-22 | Forms | The agreements queues have alarms for age, depth and dead-letter messages | CONFIRMED | [24](24-messaging-infrastructure-and-alerting.md) |
| N-01 | Meeting context | The monolith no longer uses SendGrid directly | CONTEXT ONLY | [00](00-executive-summary.md) |
| N-02 | Meeting context | WhatsApp reuses another product's integration and may be rebuilt | CONTEXT ONLY | [06](06-whatsapp-deep-dive.md) |
| N-03 | Meeting context | One Twilio sub-account per location | CONFIRMED | [09](09-provider-integrations.md) |
| N-04 | Meeting context | A move to one SendGrid account per location has been considered | CONTEXT ONLY | [21](21-ips-template-prefill-glofox.md) |
| N-05 | Meeting context | Decision records, Confluence pages and Miro boards exist | CONTEXT ONLY | [17](17-unknowns-and-gaps.md) |
| N-06 | Meeting context | SMS credit billing is manual | CONTEXT ONLY | [21](21-ips-template-prefill-glofox.md) |

## Records

### Architecture

**A-01**

| Field | Value |
|---|---|
| Finding | Every send runs through an SQS consumer in `communications` |
| Explanation | A base consumer type starts the receive loop; one consumer per channel wraps it. |
| Repository | `communications` |
| File | `cmd/communications/internal/queue/consumer.go` |
| Function/Class | `Consumer`, `Start` |
| Line Reference | L40-L88 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The subscriptions and filter policies that feed the queues are defined in `gf-app-infra`; see I-01 and I-02. |
| Discussed in | [02](02-overall-architecture.md) |

**A-02**

| Field | Value |
|---|---|
| Finding | Queue names and event names come from a generated contract library |
| Explanation | The consumer for the email queue hard-codes the queue name pattern and switches on the event attribute. |
| Repository | `communications` |
| File | `vendor/github.com/glofoxinc/message-libs-go/consumer/communications_send_email.go` |
| Function/Class | `ConsumeSendEmail` |
| Line Reference | L24-L47 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Vendored copy at v0.0.362. The generator's own repository was not provided. |
| Discussed in | [15](15-cross-repository-dependencies.md) |

**A-03**

| Field | Value |
|---|---|
| Finding | The API and all consumers are one binary; consumers start when a runtime flag is on |
| Explanation | `main` registers the consumers inside a block guarded by the consumers-enabled flag. |
| Repository | `communications` |
| File | `cmd/communications/main.go` |
| Function/Class | `main` |
| Line Reference | L406-L417 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [02](02-overall-architecture.md) |

**A-04**

| Field | Value |
|---|---|
| Finding | The API deployment also has consumers enabled in the platform environment |
| Explanation | The deployment variable file for the API sets both consumer switches to true. |
| Repository | `communications` |
| File | `.circleci/deployment-config/communications/platform.tfvars` |
| Function/Class | environment variables |
| Line Reference | L33-L34 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | A variable file, not observed runtime state. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**A-05**

| Field | Value |
|---|---|
| Finding | `communications` opens three MongoDB databases, including the monolith's |
| Explanation | Handlers are created for the Core API database, the Communications database and the Desk database. |
| Repository | `communications` |
| File | `cmd/communications/main.go` |
| Function/Class | `main` |
| Line Reference | L139-L147 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [11](11-data-storage-and-models.md) |

**A-06**

| Field | Value |
|---|---|
| Finding | Staff send endpoints publish commands; they do not call a provider |
| Explanation | The SMS processing service builds one command per user and publishes it. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendsms/processing/service.go` |
| Function/Class | `Process`, `processPublishing` |
| Line Reference | L34-L73 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [03](03-sms-deep-dive.md) |

### SMS

**S-01**

| Field | Value |
|---|---|
| Finding | One function orchestrates an SMS send |
| Explanation | Location, configuration, consent, recipient, suffix, credits, debit, Twilio call, transaction, interaction, in that order. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendsms/service.go` |
| Function/Class | `SendSMS` |
| Line Reference | L110-L198 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [03](03-sms-deep-dive.md) |

**S-02**

| Field | Value |
|---|---|
| Finding | Credits are debited with an atomic conditional update |
| Explanation | The update matches only when the balance is at least the number of credits needed. |
| Repository | `communications` |
| File | `cmd/communications/internal/repo/send_sms/repo.go` |
| Function/Class | `ConsumeCredits` |
| Line Reference | L29-L42 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [03](03-sms-deep-dive.md) |

**S-03**

| Field | Value |
|---|---|
| Finding | The Twilio sender is chosen from the location's configuration |
| Explanation | A mixed service wins; otherwise the marketing or transactional service by the marketing flag. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/messageconfiguration/res.go` |
| Function/Class | `FetchConfiguration` |
| Line Reference | L53-L65 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Which number Twilio picks inside the messaging service is provider behaviour. |
| Discussed in | [09](09-provider-integrations.md) |

**S-04**

| Field | Value |
|---|---|
| Finding | An SMS can be sent twice after a late failure |
| Explanation | If saving the transaction fails after Twilio accepted the message, an error is returned and the command is retried. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendsms/service.go` |
| Function/Class | `SendSMS` |
| Line Reference | L186-L194 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Read from control flow; not exercised. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**S-05**

| Field | Value |
|---|---|
| Finding | Twilio signature validation is enforced only when the environment is named `platform` |
| Explanation | Any other non-empty environment name skips validation. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/webhook/auth.go` |
| Function/Class | `shouldSkipSignatureValidation` |
| Line Reference | L119-L129 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [14](14-security-and-compliance.md) |

**S-06**

| Field | Value |
|---|---|
| Finding | Reply keywords change SMS consent |
| Explanation | The upper-cased body is compared with fixed opt-out and opt-in lists; it is not trimmed. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/webhook/inbound_sms/service.go` |
| Function/Class | `checkUserConsent` |
| Line Reference | L248-L258 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [08](08-communication-preferences.md) |

**S-07**

| Field | Value |
|---|---|
| Finding | Provisioning creates a Twilio sub-account and messaging services per location |
| Explanation | Validation, sub-account creation, then split or mixed service set-up. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/messageconfiguration/service.go` |
| Function/Class | `CreateMessageConfigs` |
| Line Reference | L233-L272 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | No Twilio API was called to confirm resulting resources. |
| Discussed in | [03](03-sms-deep-dive.md) |

**S-08**

| Field | Value |
|---|---|
| Finding | Horus has a second SMS send path that publishes an event instead of calling Twilio |
| Explanation | Users are selected, a suffix appended, an SMS event published and a transaction saved. |
| Repository | `horus` |
| File | `app/src/messages/services/messageService.ts` |
| Function/Class | `sendMessage` |
| Line Reference | L77-L92 |
| Evidence Type | Direct code implementation |
| Confidence | PARTIALLY VERIFIED |
| Limitations | The consumer that turns the event into a Twilio call is the Twilio runtime of `notifier-pusher`, read on 18 December 2026; see H-02. |
| Discussed in | [03](03-sms-deep-dive.md) |

**S-09**

| Field | Value |
|---|---|
| Finding | Desk carries its own Twilio client |
| Explanation | A wrapper around the Twilio REST client used for sender set-up and regulatory bundles. |
| Repository | `gopkg` |
| File | `pkg/clients/sms/interfaces/twilio/client.go` |
| Function/Class | client constructor |
| Line Reference | L73-L74 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | How much of it is still used alongside the `communications` provisioning routes is unknown. |
| Discussed in | [09](09-provider-integrations.md) |

**S-10**

| Field | Value |
|---|---|
| Finding | One corporate group's shared Twilio set-up is written into code |
| Explanation | A constructor returns a fixed configuration with shared account and short codes. |
| Repository | `communications` |
| File | `cmd/communications/internal/repo/configuration/repo.go` |
| Function/Class | shared-configuration constructor |
| Line Reference | L132-L154 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Identifier values are deliberately not reproduced. |
| Discussed in | [10](10-tenant-configuration.md) |

**S-11**

| Field | Value |
|---|---|
| Finding | Horus refunds credits when a caller reports a failed message |
| Explanation | The service marks the transaction as failed and refunds its credits. |
| Repository | `horus` |
| File | `app/src/messages/services/messageReportsService.ts` |
| Function/Class | `updateFailedMessageRequest` |
| Line Reference | L16-L21 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The caller of the route is the Twilio task of `notifier-pusher`, read on 18 December 2026; see H-04. |
| Discussed in | [03](03-sms-deep-dive.md) |

### Email

**M-01**

| Field | Value |
|---|---|
| Finding | One handler orchestrates an email send |
| Explanation | Build request, blocklist, attachments, consent decision, send, persist, clean up, interaction. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendmail/handler.go` |
| Function/Class | `Handle` |
| Line Reference | L76-L134 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [04](04-email-deep-dive.md) |

**M-02**

| Field | Value |
|---|---|
| Finding | Email consent is read from the Core API member record |
| Explanation | An explicit email consent flag wins; otherwise the older marketing flag is used. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/member.go` |
| Function/Class | `ConsentEmail` |
| Line Reference | L168-L184 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**M-03**

| Field | Value |
|---|---|
| Finding | The SendGrid sub-user is chosen by environment, sender type and corporate ID |
| Explanation | Non-production and test go to a test key; system to a system key; customer to a corporate key or the shared one. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendmail/handler.go` |
| Function/Class | `getSubUserApiKey` |
| Line Reference | L185-L210 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [04](04-email-deep-dive.md) |

**M-04**

| Field | Value |
|---|---|
| Finding | SendGrid is called with a plain HTTPS request and no retry |
| Explanation | POST to the v3 mail-send path with a bearer key; any non-success status is an error. |
| Repository | `communications` |
| File | `cmd/communications/internal/sendgrid/client.go` |
| Function/Class | `SendMail` |
| Line Reference | L38-L79 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [09](09-provider-integrations.md) |

**M-05**

| Field | Value |
|---|---|
| Finding | The email send API returns success even when a command could not be published |
| Explanation | Publish errors are logged; the function still returns nil. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendmail/processing/service.go` |
| Function/Class | `Process` |
| Line Reference | L79-L88 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**M-06**

| Field | Value |
|---|---|
| Finding | Delivery events are processed only for campaign email in the same environment |
| Explanation | Events are skipped unless context data says origin is campaign and the environment matches. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/webhook/service.go` |
| Function/Class | `ShouldSkip` |
| Line Reference | L106-L115 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [04](04-email-deep-dive.md) |

**M-07**

| Field | Value |
|---|---|
| Finding | SendGrid event batches are verified against several public keys |
| Explanation | The payload processor tries each configured key until one verifies. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/webhook/payload.go` |
| Function/Class | `Run` |
| Line Reference | L80-L91 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | A batch whose events are all filtered out returns before this check. |
| Discussed in | [14](14-security-and-compliance.md) |

**M-08**

| Field | Value |
|---|---|
| Finding | The reports service stores events once per event ID |
| Explanation | An existence check precedes the insert. |
| Repository | `communications` |
| File | `cmd/communications-reports/internal/usecases/webhook/handler.go` |
| Function/Class | `CreateDelivery` |
| Line Reference | L89-L109 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [04](04-email-deep-dive.md) |

**M-09**

| Field | Value |
|---|---|
| Finding | The Core API falls back to direct SMTP when publishing fails |
| Explanation | On a publish exception other than a data-leak error, the mailer sends through the SendGrid SMTP configuration. |
| Repository | `api` |
| File | `app/Glofox/Domain/Transactional/Sender.php` |
| Function/Class | `send` |
| Line Reference | L91-L101 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Whether this path is hit in production is unknown. |
| Discussed in | [04](04-email-deep-dive.md) |

**M-10**

| Field | Value |
|---|---|
| Finding | Custom sending domains are constants in source |
| Explanation | Addresses and corporate IDs for specific customers are declared together. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendmail/mailmanager.go` |
| Function/Class | constants |
| Line Reference | L20-L40 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Values are not reproduced. |
| Discussed in | [10](10-tenant-configuration.md) |

**M-11**

| Field | Value |
|---|---|
| Finding | Unsubscribe headers are added only to marketing email |
| Explanation | Headers are built when unsubscribe is enabled and the message is marketing. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendmail/mailmanager.go` |
| Function/Class | `buildHeaders` |
| Line Reference | L305-L318 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [08](08-communication-preferences.md) |

### Push

**P-01**

| Field | Value |
|---|---|
| Finding | `communications` decides push eligibility and emits an event |
| Explanation | Resolve delivery, save feed record, publish the mobile-notification event, add interaction. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendpush/service.go` |
| Function/Class | `SendPush` |
| Line Reference | L118-L137 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [05](05-push-notifications-deep-dive.md) |

**P-02**

| Field | Value |
|---|---|
| Finding | Marketing push needs either of two flags |
| Explanation | The older marketing flag or the push consent flag being true is enough. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/sendpush/service.go` |
| Function/Class | `hasPushConsent` |
| Line Reference | L307-L314 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**P-03**

| Field | Value |
|---|---|
| Finding | A separate service delivers to FCM and APNs |
| Explanation | Parse event, exclude custom-app users, split devices, resolve route, send to both providers. |
| Repository | `communications` |
| File | `cmd/push-notifications/usecases/notification/consumer.go` |
| Function/Class | `Handle` |
| Line Reference | L78-L153 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [05](05-push-notifications-deep-dive.md) |

**P-04**

| Field | Value |
|---|---|
| Finding | The platform is inferred from token length |
| Explanation | Tokens of 64 characters or fewer are treated as iOS, longer ones as Android. |
| Repository | `communications` |
| File | `cmd/push-notifications/usecases/notification/consumer.go` |
| Function/Class | `splitDevices` |
| Line Reference | L235-L257 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [05](05-push-notifications-deep-dive.md) |

**P-05**

| Field | Value |
|---|---|
| Finding | Provider errors are logged and not retried |
| Explanation | FCM errors are collected and logged as a warning; the handler does not return them. |
| Repository | `communications` |
| File | `cmd/push-notifications/usecases/notification/consumer.go` |
| Function/Class | `sendToFirebase` |
| Line Reference | L341-L347 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**P-06**

| Field | Value |
|---|---|
| Finding | The whole push event is written to the log |
| Explanation | Two log lines print the queue message and the SNS body, which include text, tokens and an auth key field. |
| Repository | `communications` |
| File | `cmd/push-notifications/usecases/notification/consumer.go` |
| Function/Class | `Handle` |
| Line Reference | L79-L88 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Log retention and access are not visible in code. |
| Discussed in | [14](14-security-and-compliance.md) |

**P-07**

| Field | Value |
|---|---|
| Finding | The delivery-log route has no authentication middleware |
| Explanation | The route is registered on the router with only its handler. |
| Repository | `communications` |
| File | `cmd/push-notifications/usecases/notification/http.go` |
| Function/Class | `RegisterEndpoints` |
| Line Reference | L29-L33 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | No gateway route for it exists in the two gateway repositories read on 18 December 2026; see G-01 and G-02. |
| Discussed in | [14](14-security-and-compliance.md) |

**P-08**

| Field | Value |
|---|---|
| Finding | Device registration only publishes an event |
| Explanation | The service logs the device and publishes a registered-devices-updated event. |
| Repository | `communications` |
| File | `cmd/push-notifications/usecases/device/service.go` |
| Function/Class | `Register` |
| Line Reference | L27-L30 |
| Evidence Type | Direct code implementation |
| Confidence | PARTIALLY VERIFIED |
| Limitations | The consumer that writes the device to the member record is not in the analysed repositories. |
| Discussed in | [05](05-push-notifications-deep-dive.md) |

**P-09**

| Field | Value |
|---|---|
| Finding | The APNs certificate is chosen by namespace, then by bundle |
| Explanation | Two S3 paths are built; the namespace certificate is preferred when it exists. |
| Repository | `communications` |
| File | `cmd/push-notifications/usecases/notification/consumer.go` |
| Function/Class | `resolvePushRoute` |
| Line Reference | L162-L209 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [05](05-push-notifications-deep-dive.md) |

**P-10**

| Field | Value |
|---|---|
| Finding | The Core API group message applies the same consent rule and the same bypass flag as the newer handler |
| Explanation | Recipients must be active and have a device; unless the bypass flag is set they must also have the older marketing flag or push consent. |
| Repository | `api` |
| File | `app/Glofox/Domain/Notifications/UseCase/SendGroupMessage.php` |
| Function/Class | `execute`, `getUsersWithMarketingConsent` |
| Line Reference | L36-L79 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | This is the implementation the production route table points to; see G-05. |
| Discussed in | [05](05-push-notifications-deep-dive.md) |

**P-11**

| Field | Value |
|---|---|
| Finding | A batch that fails to publish in the Core API push sender is logged and not retried |
| Explanation | The sender catches the error for a batch, records the first message and continues with the next batch. |
| Repository | `api` |
| File | `app/Controller/Component/NotificationComponent.php` |
| Function/Class | `send` |
| Line Reference | L227-L310 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The response reports failure to the caller. |
| Discussed in | [05](05-push-notifications-deep-dive.md) |

### WhatsApp

**W-01**

| Field | Value |
|---|---|
| Finding | WhatsApp is sent through the GymSales HTTP API |
| Explanation | The client declares paths for templates, status, outbound messages and conversations. |
| Repository | `communications` |
| File | `cmd/communications/internal/gymsales/client.go` |
| Function/Class | path constants |
| Line Reference | L22-L28 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The provider behind GymSales is Twilio; see Y-02, read on 18 December 2026 from a separate clone. |
| Discussed in | [06](06-whatsapp-deep-dive.md) |

**W-02**

| Field | Value |
|---|---|
| Finding | One function orchestrates a WhatsApp send with soft skips |
| Explanation | Prepare, dispatch, then record an interaction; an empty content type means skip. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/whatsapp/send/service.go` |
| Function/Class | `SendWhatsApp` |
| Line Reference | L235-L255 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [06](06-whatsapp-deep-dive.md) |

**W-03**

| Field | Value |
|---|---|
| Finding | A monthly allowance is reserved before each send |
| Explanation | Period start is computed in the location's time zone, a limit resolved and a slot taken. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/whatsapp/send/service.go` |
| Function/Class | `reserveSend` |
| Line Reference | L465-L491 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [06](06-whatsapp-deep-dive.md) |

**W-04**

| Field | Value |
|---|---|
| Finding | The idempotency key is new for each handler run |
| Explanation | A UUID is generated inside the call and reused only for that call's internal retries. |
| Repository | `communications` |
| File | `cmd/communications/internal/gymsales/client.go` |
| Function/Class | `PostOutboundMessage` |
| Line Reference | L116-L146 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | How GymSales treats repeated content with different keys is unknown. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**W-05**

| Field | Value |
|---|---|
| Finding | The session window is reported by Glofox, not enforced by it |
| Explanation | A function returns the latest inbound time for display; the send path does not call it. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/whatsapp/conversations/service.go` |
| Function/Class | `MessagingWindow` |
| Line Reference | L114-L122 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | GymSales enforces a 24-hour window for free text; see Y-03, read on 18 December 2026. |
| Discussed in | [06](06-whatsapp-deep-dive.md) |

**W-06**

| Field | Value |
|---|---|
| Finding | The inbound webhook is verified with an HMAC and a freshness window |
| Explanation | Body and timestamp are verified with a shared secret; failures return 401. |
| Repository | `communications` |
| File | `pkg/http/middleware/hmac.go` |
| Function/Class | `HMACAuthorization` |
| Line Reference | L29-L70 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [14](14-security-and-compliance.md) |

**W-07**

| Field | Value |
|---|---|
| Finding | No code writes allowance records |
| Explanation | The allowances repository exposes only a find function. |
| Repository | `communications` |
| File | `cmd/communications/internal/repo/message_allowances/repo.go` |
| Function/Class | `Find` |
| Line Reference | L29-L39 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Records may be created by tooling outside these repositories. |
| Discussed in | [10](10-tenant-configuration.md) |

### Consent

**C-01**

| Field | Value |
|---|---|
| Finding | Consent is modelled as channel by purpose |
| Explanation | Five channels and three purposes are declared as constants. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/consent_schema.go` |
| Function/Class | constants |
| Line Reference | L12-L28 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-02**

| Field | Value |
|---|---|
| Finding | A default schema applies when a location has none |
| Explanation | Marketing defaults are off for email and SMS and on for push; WhatsApp is mixed and off. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/consent_schema.go` |
| Function/Class | `DefaultConsentSchema` |
| Line Reference | L63-L108 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-03**

| Field | Value |
|---|---|
| Finding | The schema for a new location is chosen by country in code |
| Explanation | A map from country code to schema, with one corporate-specific rule. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/consent/service.go` |
| Function/Class | `resolveCountrySchemaID` |
| Line Reference | L132-L150 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Schema documents themselves are data and were not inspected. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-04**

| Field | Value |
|---|---|
| Finding | Send-time rules differ with and without a schema, and for SMS |
| Explanation | Without a schema transactional is allowed, except SMS on a mixed sender; with one, it follows the member's status when the schema is split or mixed. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/consent/consent_status_resolver.go` |
| Function/Class | `ResolveSMS` and helpers |
| Line Reference | L104-L166 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-05**

| Field | Value |
|---|---|
| Finding | The two consent stores are merged with the Core API value taking priority |
| Explanation | Priority purposes overwrite fallback purposes channel by channel. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/user_consent.go` |
| Function/Class | `MergeConsents` |
| Line Reference | L161-L196 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-06**

| Field | Value |
|---|---|
| Finding | Nothing is stored in `communications` for locations on the default schema |
| Explanation | Persistence is skipped with a log line when the schema is the default one. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/consent/user_consent_service.go` |
| Function/Class | `persistIfRequired` |
| Line Reference | L217-L230 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-07**

| Field | Value |
|---|---|
| Finding | The requester rule in `communications` runs only when a request is flagged for it |
| Explanation | The check is guarded by a boolean that cannot be set from JSON. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/consent/user_consent_service.go` |
| Function/Class | `validateUserAuthorization` |
| Line Reference | L232-L236 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Based on a search of non-test code at this commit; see C-07b. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-07b**

| Field | Value |
|---|---|
| Finding | Only tests set the permission-validation flag to true |
| Explanation | Test fixtures set the flag; no production caller does. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/consent/user_consent_service_test.go` |
| Function/Class | test fixtures |
| Line Reference | L705-L722 |
| Evidence Type | Automated test |
| Confidence | CONFIRMED |
| Limitations | Tests were read, not run. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-08**

| Field | Value |
|---|---|
| Finding | The Core API resolves consent through `communications` before storing its own flag |
| Explanation | Synchronise, map the legacy flag, update the member, publish an event. |
| Repository | `api` |
| File | `app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php` |
| Function/Class | `handleOnUpdate` |
| Line Reference | L75-L109 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-09**

| Field | Value |
|---|---|
| Finding | A failed consent update is swallowed in the Core API |
| Explanation | The handler call is wrapped in a catch that logs and returns the unchanged member. |
| Repository | `api` |
| File | `app/Glofox/Domain/Users/Services/Consent/SetConsentService.php` |
| Function/Class | `execute` |
| Line Reference | L84-L92 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**C-10**

| Field | Value |
|---|---|
| Finding | The older consent format trusts a request header to identify provider callbacks |
| Explanation | Requests whose user agent names Twilio or Mailchimp pass the validator. |
| Repository | `api` |
| File | `app/Glofox/Domain/Users/Validation/SetConsentValidator.php` |
| Function/Class | `validate` |
| Line Reference | L27-L55 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Not tested against a running system. |
| Discussed in | [14](14-security-and-compliance.md) |

**C-11**

| Field | Value |
|---|---|
| Finding | `automations` refuses to send when the consent check fails |
| Explanation | A null response or an exception is treated as no consent. |
| Repository | `automations` |
| File | `executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/consent/MessagingConsentChecker.java` |
| Function/Class | consent check |
| Line Reference | L58-L74 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**C-12**

| Field | Value |
|---|---|
| Finding | A schema change triggers a bulk job over the location's members |
| Explanation | Members are paged and processed by a worker pool with Slack notifications and a kill switch. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/consent/user_consent_service.go` |
| Function/Class | `BulkProcessUserConsent` |
| Line Reference | L500-L547 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

### Preferences

**F-01**

| Field | Value |
|---|---|
| Finding | An unsubscribe link shows a confirmation page only when a flag is on or unreadable |
| Explanation | With the flag off, the GET handler calls the unsubscribe function directly. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/unsubscribe/handler.go` |
| Function/Class | `UnsubscribeGet` |
| Line Reference | L69-L87 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Flag values per location were not inspected. |
| Discussed in | [08](08-communication-preferences.md) |

**F-02**

| Field | Value |
|---|---|
| Finding | The unsubscribe signature covers only the user ID |
| Explanation | A key-derivation function over the user ID and a salt; compared as strings. |
| Repository | `communications` |
| File | `cmd/communications/internal/signature/signature.go` |
| Function/Class | signature functions |
| Line Reference | L10-L29 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [14](14-security-and-compliance.md) |

**F-03**

| Field | Value |
|---|---|
| Finding | The `automations` unsubscribe link acts on GET |
| Explanation | The controller handles GET and dispatches the unsubscribe command. |
| Repository | `automations` |
| File | `interfaces/web/src/main/java/com/glofox/automations/interfaces/web/controllers/UnsubscribeController.java` |
| Function/Class | `UnsubscribeController` |
| Line Reference | L14-L35 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Whether such links are still issued is unknown. |
| Discussed in | [08](08-communication-preferences.md) |

**F-04**

| Field | Value |
|---|---|
| Finding | The older Core API Twilio webhook is authorised by a query-string secret |
| Explanation | Authorisation compares a `secret` query parameter with a configured value. |
| Repository | `api` |
| File | `app/Glofox/Domain/Webhooks/Http/Requests/TwilioWebhookRequest.php` |
| Function/Class | `authorize` |
| Line Reference | L22-L25 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Whether any Twilio resource still points at this route is unknown. |
| Discussed in | [08](08-communication-preferences.md) |

### Tenancy

**T-01**

| Field | Value |
|---|---|
| Finding | Public APIs check the location in the request against the caller's token |
| Explanation | The body's location ID must equal the token's branch; Glofox staff bypass. |
| Repository | `communications` |
| File | `pkg/http/middleware/authorization.go` |
| Function/Class | `BranchRequestAuthorization` |
| Line Reference | L145-L195 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [10](10-tenant-configuration.md) |

**T-02**

| Field | Value |
|---|---|
| Finding | Eight feature flags change communication behaviour per location |
| Explanation | Flag keys are declared as constants. |
| Repository | `communications` |
| File | `pkg/flag/interfaces/flags.go` |
| Function/Class | flag constants |
| Line Reference | L8-L15 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Flag values live in the flag service and were not inspected. |
| Discussed in | [10](10-tenant-configuration.md) |

**T-03**

| Field | Value |
|---|---|
| Finding | Mixed SMS senders are limited to named corporate groups |
| Explanation | An allow-list of corporate IDs is declared in code. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/messageconfiguration/service.go` |
| Function/Class | allow-list |
| Line Reference | L160-L163 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Names are not reproduced. |
| Discussed in | [10](10-tenant-configuration.md) |

**T-04**

| Field | Value |
|---|---|
| Finding | Server-level JWT verification is off in the platform environment |
| Explanation | The variable that forces a token on every route is set to false. |
| Repository | `communications` |
| File | `.circleci/deployment-config/communications/platform.tfvars` |
| Function/Class | environment variables |
| Line Reference | L40 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | Neither gateway layer authenticates a user; see G-01 and G-02, read on 18 December 2026. |
| Discussed in | [14](14-security-and-compliance.md) |

### Data

**D-01**

| Field | Value |
|---|---|
| Finding | Each SMS attempt is stored with recipient phone and message body |
| Explanation | The transaction model has body, status and a list of users with phone numbers. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/message_transactions.go` |
| Function/Class | `MessageTransaction` |
| Line Reference | L14-L44 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Database contents were not inspected. |
| Discussed in | [11](11-data-storage-and-models.md) |

**D-02**

| Field | Value |
|---|---|
| Finding | The Twilio sub-account auth token is stored with the location's SMS configuration |
| Explanation | The configuration model has an auth-token field read as a string. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/configuration.go` |
| Function/Class | `MessageConfigService` |
| Line Reference | L46-L54 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Encryption at rest is an infrastructure property. The MongoDB clusters are not defined in the infrastructure repositories read on 18 December 2026. An internal route also returns this token; see H-05. |
| Discussed in | [14](14-security-and-compliance.md) |

**D-03**

| Field | Value |
|---|---|
| Finding | Email events are stored in two MySQL tables |
| Explanation | A migration creates delivery and engagement event tables with a personal-data column. |
| Repository | `communications` |
| File | `cmd/communications-reports/migrations/1_initial_setup.up.sql` |
| Function/Class | schema migration |
| Line Reference | L2-L42 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [11](11-data-storage-and-models.md) |

**D-04**

| Field | Value |
|---|---|
| Finding | Personal data in email context is decrypted before storage |
| Explanation | A cipher derives a key from a shared password and salt and decrypts the value. |
| Repository | `communications` |
| File | `cmd/communications-reports/internal/usecases/webhook/cipher.go` |
| Function/Class | `DecryptPIIData` |
| Line Reference | L30-L67 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [14](14-security-and-compliance.md) |

**D-05**

| Field | Value |
|---|---|
| Finding | The push feed is said to expire after 14 days |
| Explanation | A comment on the repository type states the TTL. |
| Repository | `communications` |
| File | `cmd/push-notifications/interfaces/push_notifications_repository.go` |
| Function/Class | repository comment |
| Line Reference | L44-L46 |
| Evidence Type | Documentation |
| Confidence | PARTIALLY VERIFIED |
| Limitations | The index is not created in this repository. |
| Discussed in | [11](11-data-storage-and-models.md) |

**D-06**

| Field | Value |
|---|---|
| Finding | Consent history records IP addresses, actor and source |
| Explanation | The history model declares those fields. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/user_consent_history.go` |
| Function/Class | `UserConsentHistory` |
| Line Reference | L9-L27 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [11](11-data-storage-and-models.md) |

### Reliability

**R-01**

| Field | Value |
|---|---|
| Finding | A handler error returns the command to the queue; success deletes it |
| Explanation | On error the driver changes visibility; otherwise it deletes the message. |
| Repository | `communications` |
| File | `vendor/github.com/glofoxinc/message-libs-go/sqs/driver_v1.go` |
| Function/Class | message processing |
| Line Reference | L160-L199 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**R-02**

| Field | Value |
|---|---|
| Finding | Consumers read ten messages with a 120-second visibility, and use the same value after a failure |
| Explanation | Constants set the batch and timeout; each consumer passes the timeout as the failure visibility. |
| Repository | `communications` |
| File | `cmd/communications/internal/queue/smsconsumer.go` |
| Function/Class | consumer settings |
| Line Reference | L64-L66 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**R-03**

| Field | Value |
|---|---|
| Finding | A queue allows two receives by default; the next failure moves the message to a dead-letter queue |
| Explanation | The queue module sets a default maximum receive count of two, a default visibility of 30 seconds and a default retention of one day. The first version of this index recorded this as not found; the infrastructure repository was read on 18 December 2026. |
| Repository | `gf-app-infra` |
| File | `modules/sqs/variables.tf` |
| Function/Class | `max_receive_count`, `visibility_timeout_seconds`, `message_retention_seconds` |
| Line Reference | L47-L63 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | A module call can override the defaults. None of the nine `communications` queues does; see I-01. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**R-04**

| Field | Value |
|---|---|
| Finding | The push consumer changes visibility only for a typed retryable error |
| Explanation | Other errors leave the message to reappear when the queue's own timeout ends. |
| Repository | `communications` |
| File | `pkg/aws/sqs_consumer_interfaces.go` |
| Function/Class | `processMessage` |
| Line Reference | L165-L187 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [12](12-reliability-and-error-handling.md) |

**R-05**

| Field | Value |
|---|---|
| Finding | A priority email consumer exists; no publisher of priority email was found |
| Explanation | The consumer reads a separate queue when its flag is on. |
| Repository | `communications` |
| File | `cmd/communications/internal/queue/email_priority_consumer.go` |
| Function/Class | priority consumer |
| Line Reference | L31-L63 |
| Evidence Type | Direct code implementation |
| Confidence | PARTIALLY VERIFIED |
| Limitations | The producer was not found in the analysed repositories. |
| Discussed in | [17](17-unknowns-and-gaps.md) |

### Security

**X-01**

| Field | Value |
|---|---|
| Finding | Internal routes share one API key |
| Explanation | A middleware compares a header value with one configured key in constant time. |
| Repository | `communications` |
| File | `pkg/http/middleware/authorization.go` |
| Function/Class | `APIKeyAuthorization` |
| Line Reference | L202-L223 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [14](14-security-and-compliance.md) |

**X-02**

| Field | Value |
|---|---|
| Finding | Recipient phone and message text are attached to traces |
| Explanation | The Twilio request and response objects are added as trace attributes. |
| Repository | `communications` |
| File | `cmd/communications/internal/twilio/sms.go` |
| Function/Class | `Send` |
| Line Reference | L64-L65 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Trace retention and access are not visible. |
| Discussed in | [14](14-security-and-compliance.md) |

**X-03**

| Field | Value |
|---|---|
| Finding | A staff record is dumped to the log |
| Explanation | The raw response body and a structure dump are logged. |
| Repository | `communications` |
| File | `cmd/communications/internal/member/client.go` |
| Function/Class | `StaffData` |
| Line Reference | L206-L216 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [14](14-security-and-compliance.md) |

**X-04**

| Field | Value |
|---|---|
| Finding | The push event carries an auth key that the consumer never checks |
| Explanation | The event payload declares the field; no validation code reads it. |
| Repository | `communications` |
| File | `cmd/push-notifications/domain/notification_entry.go` |
| Function/Class | `NotificationEvent` |
| Line Reference | L168-L198 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Another consumer outside these repositories may check it. |
| Discussed in | [14](14-security-and-compliance.md) |

**X-05**

| Field | Value |
|---|---|
| Finding | Provider account identifiers are present in source |
| Explanation | Constants hold identifiers for one corporate group's shared account. |
| Repository | `communications` |
| File | `cmd/communications/internal/repo/configuration/repo.go` |
| Function/Class | constants |
| Line Reference | L24-L30 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Values are deliberately not reproduced. |
| Discussed in | [14](14-security-and-compliance.md) |

### Cross-repository

**K-01**

| Field | Value |
|---|---|
| Finding | `automations` publishes commands with event names it defines itself |
| Explanation | The publisher resolves the commands topic and sets the event attribute. |
| Repository | `automations` |
| File | `infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java` |
| Function/Class | `publishCommand` |
| Line Reference | L47-L81 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [15](15-cross-repository-dependencies.md) |

**K-02**

| Field | Value |
|---|---|
| Finding | The Core API calls internal `communications` routes |
| Explanation | Endpoint constants for attachments, moderation, consents and schemas. |
| Repository | `api` |
| File | `app/Glofox/Domain/Communications/Services/CommunicationsClient.php` |
| Function/Class | endpoint constants |
| Line Reference | L27-L32 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [15](15-cross-repository-dependencies.md) |

**K-03**

| Field | Value |
|---|---|
| Finding | Horus calls internal `communications` routes |
| Explanation | Consent status, SMS configuration and latest-message endpoints. |
| Repository | `horus` |
| File | `app/src/common/http/communicationsHttpClient.ts` |
| Function/Class | HTTP client |
| Line Reference | L73-L172 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [15](15-cross-repository-dependencies.md) |

**K-04**

| Field | Value |
|---|---|
| Finding | Desk proxies SMS configuration requests to `communications` |
| Explanation | Routes for creating and deleting configuration, bundles and verification. |
| Repository | `gopkg` |
| File | `cmd/desk/usecases/communications/http.go` |
| Function/Class | route registration |
| Line Reference | L24-L45 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [15](15-cross-repository-dependencies.md) |

**K-05**

| Field | Value |
|---|---|
| Finding | A `notifier-pusher` service consumes many platform events |
| Explanation | The contract defines its queue and a long list of events including SMS and push events. |
| Repository | `communications` |
| File | `vendor/github.com/glofoxinc/message-libs-go/consumer/notifier_pusher_notifier_pusher.go` |
| Function/Class | consumer definition |
| Line Reference | L79-L114 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The contract shows the subscription. What the service does with the events was read on 18 December 2026; see H-01 to H-08. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**K-06**

| Field | Value |
|---|---|
| Finding | One GitHub team owns the `communications` repository |
| Explanation | A catch-all rule assigns the repository to a team handle. |
| Repository | `communications` |
| File | `CODEOWNERS` |
| Function/Class | ownership rule |
| Line Reference | L1-L2 |
| Evidence Type | Configuration |
| Confidence | CONFIRMED |
| Limitations | Says nothing about people or responsibilities. |
| Discussed in | [17](17-unknowns-and-gaps.md) |

### Other capabilities

**O-01**

| Field | Value |
|---|---|
| Finding | In-app announcements are served by `communications` from the monolith's collection |
| Explanation | The model maps to the `announcements` collection; the use case has list, upsert and remove but no send. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/announcement.go` |
| Function/Class | `Announcement` |
| Line Reference | L79-L105 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Whether another service notifies members about new announcements is unknown. |
| Discussed in | [22](22-announcements-and-supporting-capabilities.md) |

**O-02**

| Field | Value |
|---|---|
| Finding | Content moderation is an internal route backed by Azure OpenAI |
| Explanation | One API-key route forwards text for a moderation verdict. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/moderation/handler.go` |
| Function/Class | `setupRoutes` |
| Line Reference | L33-L40 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Not part of the send paths; callers were not all traced. |
| Discussed in | [22](22-announcements-and-supporting-capabilities.md) |

### Templates

**L-01**

| Field | Value |
|---|---|
| Finding | Transactional email templates have defaults and per-location overrides |
| Explanation | Two models, one for overrides and one for defaults. |
| Repository | `communications` |
| File | `cmd/communications/internal/model/transactional_message.go` |
| Function/Class | template models |
| Line Reference | L18-L53 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [20](20-communication-templates-deep-dive.md) |

**L-02**

| Field | Value |
|---|---|
| Finding | Automation email templates are stored by `automations` |
| Explanation | An entity with location, namespace, corporate ID, content and an enterprise flag. |
| Repository | `automations` |
| File | `workflows/src/main/java/com/glofox/automations/email_templates/domain/entities/EmailTemplate.java` |
| Function/Class | `EmailTemplate` |
| Line Reference | L14-L26 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [20](20-communication-templates-deep-dive.md) |

**L-03**

| Field | Value |
|---|---|
| Finding | `automations` and `communications` keep separate token lists |
| Explanation | An enum of 43 merge tags in one; 22 constants in the other. |
| Repository | `automations` |
| File | `common/src/main/java/com/glofox/automations/common/tokenizer/Tokens.java` |
| Function/Class | `Tokens` |
| Line Reference | L3-L47 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The `communications` list is at `cmd/gk/tokenizer/tokens.go`, lines 3 to 26. |
| Discussed in | [20](20-communication-templates-deep-dive.md) |

### Automation decisions

**U-01**

| Field | Value |
|---|---|
| Finding | Quiet hours exist for instant event triggers in `automations` |
| Explanation | A trigger whose setting asks for it is held when the location's local time is before 09:00 or after 20:00. |
| Repository | `automations` |
| File | `triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java` |
| Function/Class | `isWithinQuietHours`, `shouldScheduleDueToQuietHours` |
| Line Reference | L237-L260 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Covers only instant event triggers that set `skip_quiet_hours`. The two times are fixed in code. Staff sends, campaigns and scheduled triggers are not covered. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-02**

| Field | Value |
|---|---|
| Finding | A held trigger is stored and run the next morning |
| Explanation | The action is saved for 09:00 local time plus a random 0 to 120 minutes, on the same day or the next. |
| Repository | `automations` |
| File | `triggers/src/main/java/com/glofox/automations/event_triggers/application/commands/execution_time_evaluator/ExecutionTimeEvaluatorCommandHandler.java` |
| Function/Class | `scheduleQuietHourTriggers` |
| Line Reference | L160-L192 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-03**

| Field | Value |
|---|---|
| Finding | Payment-failed triggers must use quiet hours |
| Explanation | The validator rejects a payment-failed trigger unless the quiet-hours setting is present and true. |
| Repository | `automations` |
| File | `triggers/src/main/java/com/glofox/automations/triggers/application/common/validation/commands/targets/payment/PaymentFailedTargetValidator.java` |
| Function/Class | `PaymentFailedTargetValidator` (constructor) |
| Line Reference | L45-L51 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-04**

| Field | Value |
|---|---|
| Finding | A workflow action is skipped when the trigger already messaged the recipient |
| Explanation | Before executing, the handler looks for an execution record for this trigger and recipient and returns if one exists. |
| Repository | `automations` |
| File | `executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java` |
| Function/Class | `handleCommand` |
| Line Reference | L60-L71 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | A check followed by an action, not a lock. It does not cover a redelivery inside `communications`. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-05**

| Field | Value |
|---|---|
| Finding | A campaign action is skipped when the campaign message already reached the recipient |
| Explanation | Same guard, keyed by campaign message and recipient, with no time window. |
| Repository | `automations` |
| File | `executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteCampaignActionCommandHandler.java` |
| Function/Class | `handleCommand` |
| Line Reference | L60-L73 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Same limits as U-04. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-06**

| Field | Value |
|---|---|
| Finding | How far back an earlier send counts depends on the target type |
| Explanation | The query is built per target type: 24 hours by default, per booking, per invoice, since the start of the month, or ever. |
| Repository | `automations` |
| File | `infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/queries/TriggerTargetExecutionQueryBuilder.java` |
| Function/Class | `buildQueryForTargetType` |
| Line Reference | L46-L59 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-07**

| Field | Value |
|---|---|
| Finding | The execution record is written after the send, and a failure to write it is swallowed |
| Explanation | The handler catches any error from the post-send steps, logs it and does not rethrow. |
| Repository | `automations` |
| File | `executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/ExecuteActionCommandHandler.java` |
| Function/Class | `handleCommand` |
| Line Reference | L95-L105 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | A later redelivery would then find no record and request the message again. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-08**

| Field | Value |
|---|---|
| Finding | A workflow trigger run is cancelled above a recipient limit |
| Explanation | When the recipient count exceeds the limit for the target type an exception is thrown and nobody is messaged. |
| Repository | `automations` |
| File | `infrastructure/src/main/java/com/glofox/automations/infrastructure/repositories/executors/core/targets/TargetLimitManager.java` |
| Function/Class | `validateTargetLimit` |
| Line Reference | L18-L27 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Applies to workflow triggers. No limit was found on campaign audiences. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-09**

| Field | Value |
|---|---|
| Finding | Recipient limits are platform-wide settings |
| Explanation | One value per target type in the application properties, between 200 and 650. |
| Repository | `automations` |
| File | `src/main/resources/application.properties` |
| Function/Class | `target.limit.*` |
| Line Reference | L43-L64 |
| Evidence Type | Configuration |
| Confidence | CONFIRMED |
| Limitations | Values in the repository; deployed overrides, if any, were not analysed. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-10**

| Field | Value |
|---|---|
| Finding | Campaign audiences come from the `member-aggregate` service |
| Explanation | The handler asks the campaign target repository for the audience and publishes one action per member. |
| Repository | `automations` |
| File | `executors/src/main/java/com/glofox/automations/executors/application/commands/campaigns/ExecuteCampaignMessageCommandHandler.java` |
| Function/Class | `handleCommand` |
| Line Reference | L56-L66 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The service itself was not analysed. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-11**

| Field | Value |
|---|---|
| Finding | `member-aggregate` is called over HTTP, filtered by audience ID |
| Explanation | The client builds the users route for a location with an audience ID and pages through the result. |
| Repository | `automations` |
| File | `infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiMemberAggregateClient.java` |
| Function/Class | `filterByAudienceId` |
| Line Reference | L60-L68 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The service itself was not analysed. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-12**

| Field | Value |
|---|---|
| Finding | An enterprise campaign becomes one campaign per location |
| Explanation | The start handler publishes one event for every targeted location. |
| Repository | `automations` |
| File | `executors/src/main/java/com/glofox/automations/executors/application/commands/enterprise_campaigns/StartEnterpriseCampaignCommandHandler.java` |
| Function/Class | `handleCommand`, `startEnterpriseCampaign` |
| Line Reference | L37-L61 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-13**

| Field | Value |
|---|---|
| Finding | Scheduled campaign messages are picked up every two minutes |
| Explanation | A locked cron job asks for campaign messages due for execution and starts them. |
| Repository | `automations` |
| File | `interfaces/scheduler/src/main/java/com/glofox/automations/interfaces/scheduler/campaigns/CampaignMessageExecutionScheduler.java` |
| Function/Class | `executeCampaignMessages` |
| Line Reference | L34-L58 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The cron expression is in the application properties. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-14**

| Field | Value |
|---|---|
| Finding | A failing listener rethrows so that the queue delivers the message again |
| Explanation | The failure handler logs and throws, because the deletion policy would otherwise treat the message as handled. |
| Repository | `automations` |
| File | `interfaces/events/src/main/java/com/glofox/automations/interfaces/events/BaseEventListener.java` |
| Function/Class | `processFailure` |
| Line Reference | L143-L152 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The redrive policy of the deployed queues was not analysed. |
| Discussed in | [23](23-automations-send-decisions.md) |

**U-15**

| Field | Value |
|---|---|
| Finding | A dead-letter-queue triage tool exists in `automations` |
| Explanation | Its README describes classification of dead-lettered messages from validity attributes, a dry-run default and guarded redrive. |
| Repository | `automations` |
| File | `scripts/dlq-triage/README.md` |
| Function/Class | README |
| Line Reference | L1-L66 |
| Evidence Type | Documentation |
| Confidence | PARTIALLY VERIFIED |
| Limitations | Read from the README only; the tool was not run and its code was not read. |
| Discussed in | [23](23-automations-send-decisions.md) |

### Core API transactional

**V-01**

| Field | Value |
|---|---|
| Finding | The Core API registers listeners that send transactional mail on business events |
| Explanation | One provider attaches fifteen listener classes to membership, booking, payment, agreement and account events. |
| Repository | `api` |
| File | `app/Glofox/Domain/Transactional/Events/Providers/ListenerProvider.php` |
| Function/Class | `provideListeners` |
| Line Reference | L44-L76 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Four more listeners are registered by other providers; one has no registration found. |
| Discussed in | [04](04-email-deep-dive.md) |

**V-02**

| Field | Value |
|---|---|
| Finding | The Core API has 22 transactional message identifiers |
| Explanation | They are constants of one enumeration class. |
| Repository | `api` |
| File | `app/Glofox/Domain/Transactional/Messages/Identifier.php` |
| Function/Class | `Identifier` |
| Line Reference | L35-L56 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [04](04-email-deep-dive.md) |

**V-03**

| Field | Value |
|---|---|
| Finding | Password-reset mail is started by the Core API and sent as system mail |
| Explanation | The listener renders the reset message for the location and calls the sender with the system sub-type. |
| Repository | `api` |
| File | `app/Glofox/Domain/Transactional/Events/Listeners/SendPasswordResetMessage.php` |
| Function/Class | `handle` |
| Line Reference | L35-L86 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Other services may send their own reset mail; that was not analysed. |
| Discussed in | [04](04-email-deep-dive.md) |

**V-04**

| Field | Value |
|---|---|
| Finding | Core API transactional mail is rendered in the location's language |
| Explanation | The dispatcher sets the translator for the location before the template is generated. |
| Repository | `api` |
| File | `app/Glofox/Domain/Transactional/MessageDispatcher.php` |
| Function/Class | `dispatchTo` |
| Line Reference | L86-L108 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The language belongs to the location, not to the member. |
| Discussed in | [20](20-communication-templates-deep-dive.md) |

**V-05**

| Field | Value |
|---|---|
| Finding | Bank-account notices go to the location's administrators |
| Explanation | The listener loads the active administrators of the location and dispatches the notice to each. |
| Repository | `api` |
| File | `app/Glofox/Domain/Transactional/Events/Listeners/SendExternalAccountCreatedMessage.php` |
| Function/Class | `handle` |
| Line Reference | L45-L95 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [04](04-email-deep-dive.md) |

### Infrastructure

**I-01**

| Field | Value |
|---|---|
| Finding | Each `communications` queue is subscribed to a topic with a filter on the event name |
| Explanation | One module call per queue names the queue, its dead-letter queue, the topic and the filter. The email queue accepts two event names. |
| Repository | `gf-app-infra` |
| File | `modules.tf` |
| Function/Class | `communications_send_email_sqs` |
| Line Reference | L2258-L2272 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | Who may publish to the topic is set inside a shared module that was not provided. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**I-02**

| Field | Value |
|---|---|
| Finding | A dead-letter queue is created for every queue and keeps messages for 14 days |
| Explanation | The module creates the dead-letter queue with a fixed retention and points the main queue's redrive policy at it. |
| Repository | `gf-app-infra` |
| File | `modules/sqs/main.tf` |
| Function/Class | `glofox-events-deadletter-queue`, `gf-sqs-queue` |
| Line Reference | L4-L28 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | No code that reads or replays a `communications` dead-letter queue was found. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**I-03**

| Field | Value |
|---|---|
| Finding | The priority email queue accepts only commands whose attribute `message_group` is `high-priority` |
| Explanation | The module call for the priority queue carries a filter policy on that message attribute. |
| Repository | `gf-app-infra` |
| File | `modules.tf` |
| Function/Class | `communications_send_email_priority_sqs` |
| Line Reference | L2274-L2284 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | The queue exists only where a flag creates it; see I-04. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**I-04**

| Field | Value |
|---|---|
| Finding | The priority email queue is created in production |
| Explanation | The production variable file sets the flag that creates the priority queues. |
| Repository | `gf-app-infra` |
| File | `configs/platform.tfvars` |
| Function/Class | `communications_send_email_priority_queues_create` |
| Line Reference | L142 |
| Evidence Type | Configuration |
| Confidence | CONFIRMED |
| Limitations | The flag is not set for staging, so the priority path cannot be exercised there. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**I-05**

| Field | Value |
|---|---|
| Finding | Production sends a copy of topic messages to an HTTP endpoint through a delivery stream |
| Explanation | A delivery stream posts to an HTTP endpoint, buffers 5 MB or 300 seconds, and backs up failed records to a bucket. |
| Repository | `gf-app-infra` |
| File | `modules/kinesis-firehose/main.tf` |
| Function/Class | `http_delivery_stream` |
| Line Reference | L71-L96 |
| Evidence Type | Infrastructure definition |
| Confidence | PARTIALLY VERIFIED |
| Limitations | The subscription of each topic to the stream is made inside a shared topic module that was not provided. What the endpoint stores is unknown. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**I-06**

| Field | Value |
|---|---|
| Finding | The attachment bucket expires every object after seven days |
| Explanation | The bucket module is called with an expiry of seven days. |
| Repository | `gf-app-infra` |
| File | `modules.tf` |
| Function/Class | `module "communications"` |
| Line Reference | L2710-L2718 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | This is the only retention rule found for communication data at infrastructure level. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**I-07**

| Field | Value |
|---|---|
| Finding | The reporting database has storage encryption switched on and is not publicly reachable |
| Explanation | The database module call sets both properties. |
| Repository | `gf-app-infra` |
| File | `modules.tf` |
| Function/Class | `communications-db` |
| Line Reference | L2021-L2073 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | The MongoDB clusters that hold the Core and Communications databases are not defined in the analysed repositories. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**I-08**

| Field | Value |
|---|---|
| Finding | A queue alarm fires on the age of the oldest message |
| Explanation | The alarm module builds an alarm on the oldest-message-age metric when a threshold is given. |
| Repository | `gf-cloudwatch-alarms` |
| File | `modules/sqs-alarms/main.tf` |
| Function/Class | `sqs-oldest-message` |
| Line Reference | L27-L48 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | Evaluation periods are set inside a shared alarm module that was not provided. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

**I-09**

| Field | Value |
|---|---|
| Finding | Alarms for the WhatsApp, email-to-address and new-member queues |
| Explanation | The alarm definitions for the `communications` queues cover six of the nine queues. A keyword search of every definition and variable file for the three other queue names finds nothing. |
| Repository | `gf-cloudwatch-alarms` |
| File | `modules.tf` |
| Function/Class | `communications-webhooks-queue-alarm` and the alarm modules that follow it |
| Line Reference | L972-L1139 |
| Evidence Type | Infrastructure definition |
| Confidence | NOT FOUND |
| Limitations | Not found in this repository. Another monitoring tool may watch these queues. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

### Gateways

**G-01**

| Field | Value |
|---|---|
| Finding | The public gateway forwards `/communications/v1` and `/communications/v2` to the service |
| Explanation | Four routes send every method on the two prefixes to one integration. No authorizer is attached to them. |
| Repository | `gf-v3-infra` |
| File | `modules/http-api-gateway/main.tf` |
| Function/Class | `communications-route-all`, `communications-route-all-v2` |
| Line Reference | L533-L572 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | The service protects its own routes. Whether the gateway host can be called without passing the front door was not tested. |
| Discussed in | [25](25-gateway-routing-and-exposure.md) |

**G-02**

| Field | Value |
|---|---|
| Finding | The routing gateways check only a header that proves the call came through the front door |
| Explanation | The authorizer function compares one request header with a stored value and returns allow or deny. |
| Repository | `gf-routing-infra` |
| File | `modules/http-apigw-authorizer/lambda/origin-authorizer/index.js` |
| Function/Class | `handler` |
| Line Reference | L1-L68 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | It does not identify a user. Authentication is left to each service. |
| Discussed in | [25](25-gateway-routing-and-exposure.md) |

**G-03**

| Field | Value |
|---|---|
| Finding | In production the member consent path and the webhook path go to the Core API |
| Explanation | Two entries of the production route table name the Core API as the backend. |
| Repository | `gf-routing-infra` |
| File | `configs/routes/apigw-routing-plat.tfvars` |
| Function/Class | route entries |
| Line Reference | L976-L983 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | Routed is not the same as used; traffic is not visible in code. |
| Discussed in | [25](25-gateway-routing-and-exposure.md) |

**G-04**

| Field | Value |
|---|---|
| Finding | In production the transactional template paths go to the Core API |
| Explanation | The entries for `/messages` and `/messages/{proxy+}` name the Core API as the backend. |
| Repository | `gf-routing-infra` |
| File | `configs/routes/apigw-routing-plat.tfvars` |
| Function/Class | route entries |
| Line Reference | L253-L260 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | `communications` implements the same paths; they do not receive this traffic in production. |
| Discussed in | [25](25-gateway-routing-and-exposure.md) |

**G-05**

| Field | Value |
|---|---|
| Finding | In production the staff group-push path goes to the Core API |
| Explanation | The entry for the push-notifications path under a branch names the Core API as the backend. |
| Repository | `gf-routing-infra` |
| File | `configs/routes/apigw-routing-plat.tfvars` |
| Function/Class | route entry |
| Line Reference | L1071-L1072 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | The table for the other environments sends the group-message route to `push-notifications`. |
| Discussed in | [25](25-gateway-routing-and-exposure.md) |

**G-06**

| Field | Value |
|---|---|
| Finding | In production the registration path goes to the Core API |
| Explanation | The entry for `/2.0/register` names the Core API as the backend. |
| Repository | `gf-routing-infra` |
| File | `configs/routes/apigw-routing-plat.tfvars` |
| Function/Class | route entry |
| Line Reference | L500-L503 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | The `users` service implements the same path; see B-04. Whether it serves production is not determinable. |
| Discussed in | [25](25-gateway-routing-and-exposure.md) |

### Older SMS path and notifier-pusher

**H-01**

| Field | Value |
|---|---|
| Finding | `notifier-pusher` is one code base started as several runtimes |
| Explanation | A map assigns a list of bootloaders to each runtime name, among them triage, default and Twilio. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/services.ts` |
| Function/Class | `services` |
| Line Reference | L102-L111 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | A booking-partner runtime and two brand runtimes were not read. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**H-02**

| Field | Value |
|---|---|
| Finding | The Twilio runtime sends the SMS of the Horus path through Twilio Notify |
| Explanation | The task builds one binding per phone number and creates one notification on the location's Notify service, with a status callback to Horus. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Domain/Task/TwilioSendMessages.ts` |
| Function/Class | `execute` |
| Line Reference | L28-L89 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | How much traffic uses this path is not visible in code. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**H-03**

| Field | Value |
|---|---|
| Finding | The Twilio task reads the location's SMS configuration from an internal `communications` route |
| Explanation | The client calls the internal configuration route for a location with an API key header. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Infra/Http/CommunicationsHttpClient.ts` |
| Function/Class | `CommunicationsHttpClient.send` |
| Line Reference | L14-L28 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**H-04**

| Field | Value |
|---|---|
| Finding | A failed Twilio call on this path is reported to Horus and not retried |
| Explanation | The client posts the failure to a Horus route, which refunds the credits (see S-11). |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Infra/Http/HorusMessageFailureHttpClient.ts` |
| Function/Class | `HorusMessageFailureHttpClient.send` |
| Line Reference | L14-L32 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | If the report to Horus fails, the task throws and the event is delivered again. Read from control flow, not exercised. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**H-05**

| Field | Value |
|---|---|
| Finding | The internal SMS configuration answer includes the location's Twilio auth token |
| Explanation | The response type for each sender configuration has an auth-token field next to the account and service identifiers. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/messageconfiguration/res.go` |
| Function/Class | `MessageConfigsRes`, `ConfigServiceRes` |
| Line Reference | L5-L16 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The route is protected by the shared internal API key and has no gateway route. |
| Discussed in | [14](14-security-and-compliance.md) |

**H-06**

| Field | Value |
|---|---|
| Finding | Triage re-publishes an event once per integration, with the integration name as a label |
| Explanation | The task loops over the integrations and publishes the event to the triage topic for each. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Domain/Task/TriageIntegrationForwarder.ts` |
| Function/Class | `execute` |
| Line Reference | L29-L61 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | For an SMS event each copy carries the phone numbers and the text. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**H-07**

| Field | Value |
|---|---|
| Finding | The push event is only forwarded to partner webhooks; no task sends a push |
| Explanation | The push event handler is in the list of handlers that receive only the generic webhook task. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts` |
| Function/Class | `GENERICV2_ONLY_EVENTS` |
| Line Reference | L820-L833 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Which partners subscribed to the event is runtime data. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**H-08**

| Field | Value |
|---|---|
| Finding | Member records are posted to GymSales on member, membership and consent events |
| Explanation | The task finds a GymSales integrator for the namespace and posts the event with the member record. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Domain/Task/GymSalesUserNotify.ts` |
| Function/Class | `execute`, `sendPayload` |
| Line Reference | L33-L121 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | What GymSales stores from it was not read. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**H-09**

| Field | Value |
|---|---|
| Finding | Two containers of the Twilio runtime are configured for production |
| Explanation | The production variable file of the runtime sets the container count and the maximum. |
| Repository | `glofox` |
| File | `.circleci/deployment-config/notifier-pusher-integrations-twilio/platform.tfvars` |
| Function/Class | container settings |
| Line Reference | L5-L6 |
| Evidence Type | Configuration |
| Confidence | CONFIRMED |
| Limitations | Configured is not the same as busy. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

### Mailing-list link

**Z-01**

| Field | Value |
|---|---|
| Finding | `notifier-pusher` registers a webhook for subscribe and unsubscribe events at the mailing-list provider |
| Explanation | The client posts a webhook definition for the list with those two events switched on. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Infra/Http/MailchimpWebhookHttpClient.ts` |
| Function/Class | `MailchimpWebhookHttpClient.send` |
| Line Reference | L15-L51 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Whether the provider also reports changes that Glofox itself made is provider behaviour. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

**Z-02**

| Field | Value |
|---|---|
| Finding | The Core API webhook sets a member's email consent from the provider's event |
| Explanation | For a subscribe or unsubscribe event, every member with that email address on that list gets email consent set on or off. |
| Repository | `api` |
| File | `app/Glofox/Domain/Webhooks/Http/WebhooksController.php` |
| Function/Class | `mailchimp` |
| Line Reference | L24-L77 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | How many locations have a list connected is runtime data. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**Z-03**

| Field | Value |
|---|---|
| Finding | The webhook accepts a signature, or a shared secret in the address when the list has no signing secret |
| Explanation | The request class checks a signature header for lists with a stored secret and a query parameter otherwise. A GET is accepted without either. |
| Repository | `api` |
| File | `app/Glofox/Domain/Webhooks/Http/Requests/MailchimpWebhookRequest.php` |
| Function/Class | `authorize` |
| Line Reference | L38-L82 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Read from code; not tested. |
| Discussed in | [14](14-security-and-compliance.md) |

**Z-04**

| Field | Value |
|---|---|
| Finding | A bulk sync can write email consent from the list's status |
| Explanation | The task reads list members page by page and calls the Core API consent route for each one matched by email address. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts` |
| Function/Class | `syncMailchimpUsers` |
| Line Reference | L108-L202 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | No publisher of the action that starts it was found in the analysed repositories. |
| Discussed in | [26](26-notifier-pusher-and-horus-sms.md) |

### Users and auth services

**B-01**

| Field | Value |
|---|---|
| Finding | The `users` consumer stores one device per member and the newest registration wins |
| Explanation | The repository updates the device field only when the event's registration time is newer than the stored one. |
| Repository | `users` |
| File | `cmd/users/internal/device/internal/repository/repository.go` |
| Function/Class | `SaveDevice` |
| Line Reference | L40-L71 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | A failed update is parked in a dead-letter queue that has no alarm. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**B-02**

| Field | Value |
|---|---|
| Finding | `users` requests the password-reset email as a template-by-identifier command |
| Explanation | The publisher sends the command to the `communications` commands topic without a priority attribute. |
| Repository | `users` |
| File | `cmd/users/internal/notifications/internal/publisher/publisher.go` |
| Function/Class | `PublishPasswordResetEmail` |
| Line Reference | L215-L242 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The Core API has a password-reset email of its own; see V-03. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**B-03**

| Field | Value |
|---|---|
| Finding | At most ten password-reset requests per member in 24 hours |
| Explanation | The limiter's constants set the window and the maximum. |
| Repository | `users` |
| File | `cmd/users/internal/passwordreset/internal/ratelimit/limiter.go` |
| Function/Class | `windowTTL`, `maxRequests` |
| Line Reference | L12-L15 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The limit counts requests, not emails sent. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**B-04**

| Field | Value |
|---|---|
| Finding | Registration in `users` saves the member even when the consent sync to `communications` fails |
| Explanation | A comment marks the external calls as not fatal, and the error from the consent sync is only logged. |
| Repository | `users` |
| File | `cmd/users/internal/aggregation/service.go` |
| Function/Class | `Phase 4` block of the registration method |
| Line Reference | L178-L186 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The production route for registration points to the Core API; see G-06. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**B-05**

| Field | Value |
|---|---|
| Finding | `users` publishes `NEW_MEMBER_ADDED`, and a failed publish is only logged |
| Explanation | The notification service calls the publishers in turn and logs each error. |
| Repository | `users` |
| File | `cmd/users/internal/notifications/service.go` |
| Function/Class | `NotifyUserRegistered` |
| Line Reference | L38-L54 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | No retry and no outbox were found. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**B-06**

| Field | Value |
|---|---|
| Finding | `auth-v2` publishes sign-in codes with a high-priority attribute |
| Explanation | The email sender sets the grouping attribute to the high-priority value before publishing. |
| Repository | `auth-v2` |
| File | `cmd/auth-v2/usecase/mfa/email_service.go` |
| Function/Class | `EmailMFA.Send` |
| Line Reference | L30-L48 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | No other publisher of the attribute was found by keyword search. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**B-07**

| Field | Value |
|---|---|
| Finding | The sign-in code email is built inside `auth-v2`, outside the template system |
| Explanation | The use case generates the code, renders an HTML file of its own and hands the finished content to the sender. |
| Repository | `auth-v2` |
| File | `cmd/auth-v2/usecase/mfa/mfa.go` |
| Function/Class | `GenerateAndSendMFA` |
| Line Reference | L69-L104 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The text is English and fixed in code. |
| Discussed in | [20](20-communication-templates-deep-dive.md) |

### Audiences

**Q-01**

| Field | Value |
|---|---|
| Finding | An audience is a saved set of filters and has no consent field |
| Explanation | The filter type lists the available fields. |
| Repository | `member-aggregate` |
| File | `cmd/audiences/domain/audience_response.go` |
| Function/Class | `Filter` |
| Line Reference | L25-L89 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Consent is applied later by `automations` and `communications`. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**Q-02**

| Field | Value |
|---|---|
| Finding | `member-aggregate` resolves an audience by fetching its filters and running one query |
| Explanation | The finder reads the audience from the audiences service, merges its filters and queries the member data. |
| Repository | `member-aggregate` |
| File | `cmd/member-aggregate/usecase/users_finder.go` |
| Function/Class | `FetchUsers` |
| Line Reference | L45-L75 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**Q-03**

| Field | Value |
|---|---|
| Finding | The audience query runs through an analytics query engine against a copy of member data |
| Explanation | The query builder wraps a pass-through query to a catalogue of the engine. |
| Repository | `member-aggregate` |
| File | `cmd/member-aggregate/repository/trino_query_builder.go` |
| Function/Class | `buildAudienceUsersQuery` |
| Line Reference | L1414-L1445 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | How the copy is filled, and how old it can be, is not in the analysed repositories. |
| Discussed in | [27](27-users-auth-and-audience-services.md) |

**Q-04**

| Field | Value |
|---|---|
| Finding | The reachable count treats a missing consent record as consent |
| Explanation | The count selects a member as having consent when the consent column is null or true. |
| Repository | `member-aggregate` |
| File | `cmd/member-aggregate/repository/trino_query_builder.go` |
| Function/Class | `applyAudienceTotalReachability` |
| Line Reference | L379-L396 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The count is for display. It does not decide a send. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**Q-05**

| Field | Value |
|---|---|
| Finding | Each page of an audience is a separate query with an offset and a limit |
| Explanation | The repository appends an offset and a limit to the query for each page. |
| Repository | `member-aggregate` |
| File | `cmd/member-aggregate/repository/user_repository.go` |
| Function/Class | `GetUsers` |
| Line Reference | L88-L110 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Whether pages can be inconsistent while the copy changes was not tested. |
| Discussed in | [23](23-automations-send-decisions.md) |

### GymSales side of WhatsApp

**Y-01**

| Field | Value |
|---|---|
| Finding | The partner API that Glofox calls is protected by a bearer token |
| Explanation | The concern looks the token up and requires an active external partner. |
| Repository | `gymsales` |
| File | `app/controllers/concerns/bearer_token_authentication.rb` |
| Function/Class | `authenticate_api_token!` |
| Line Reference | L10-L33 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Only the WhatsApp path of this repository was read. |
| Discussed in | [28](28-gymsales-side-of-whatsapp.md) |

**Y-02**

| Field | Value |
|---|---|
| Finding | GymSales sends WhatsApp messages through Twilio |
| Explanation | The worker builds the message parameters and calls the provider client's message creation. |
| Repository | `gymsales` |
| File | `app/workers/external_whatsapp_sender_worker.rb` |
| Function/Class | `perform`, `send_whatsapp_message` |
| Line Reference | L37-L113 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | What the provider does with the message is provider behaviour. |
| Discussed in | [28](28-gymsales-side-of-whatsapp.md) |

**Y-03**

| Field | Value |
|---|---|
| Finding | Free text is rejected unless the recipient wrote in the last 24 hours |
| Explanation | The controller refuses a text message when the session check fails; the check looks for an inbound message in the last 24 hours. |
| Repository | `gymsales` |
| File | `app/controllers/api/v1/outbound_messages_controller.rb` |
| Function/Class | `validated_text_attributes` |
| Line Reference | L114-L128 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Glofox treats the rejection as a silent skip. |
| Discussed in | [28](28-gymsales-side-of-whatsapp.md) |

**Y-04**

| Field | Value |
|---|---|
| Finding | GymSales sends a consent notice before the first message to a recipient |
| Explanation | The model creates and sends a notice from a fixed template and chains the requested message behind it. |
| Repository | `gymsales` |
| File | `app/models/external_whatsapp.rb` |
| Function/Class | `notify_unsubscription` |
| Line Reference | L135-L172 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Glofox neither requests nor records the notice. |
| Discussed in | [28](28-gymsales-side-of-whatsapp.md) |

**Y-05**

| Field | Value |
|---|---|
| Finding | Template approval is a field that an administrator sets |
| Explanation | The permitted parameters of the administration form include the approval flag and the provider's content identifier. |
| Repository | `gymsales` |
| File | `app/controllers/admin/templates_controller.rb` |
| Function/Class | `permitted_params` |
| Line Reference | L27-L31 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | No code that reads the approval status from the provider was found by keyword search. |
| Discussed in | [28](28-gymsales-side-of-whatsapp.md) |

**Y-06**

| Field | Value |
|---|---|
| Finding | Twilio callbacks are accepted without a signature check |
| Explanation | The signature check returns true; the verification code beneath it is commented out. |
| Repository | `gymsales` |
| File | `app/services/external_whatsapp_callback.rb` |
| Function/Class | `check_signature` |
| Line Reference | L64-L74 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Read from code; not tested. |
| Discussed in | [14](14-security-and-compliance.md) |

**Y-07**

| Field | Value |
|---|---|
| Finding | A delivery status is offered to Glofox only behind a per-company switch |
| Explanation | The forwarder requires an outbound message that came from Glofox and an enabled feature switch for the company. |
| Repository | `gymsales` |
| File | `app/services/glofox_whatsapp_status_forwarder.rb` |
| Function/Class | `eligible?` |
| Line Reference | L27-L39 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The state of the switch is runtime data. |
| Discussed in | [28](28-gymsales-side-of-whatsapp.md) |

**Y-08**

| Field | Value |
|---|---|
| Finding | A route in `communications` that receives a GymSales delivery status |
| Explanation | The webhook handler registers ten routes. The only GymSales route is the inbound-message route. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/webhook/handler.go` |
| Function/Class | `RegisterEndpoints` |
| Line Reference | L106-L117 |
| Evidence Type | Direct code implementation |
| Confidence | NOT FOUND |
| Limitations | Not found at the analysed commit, which is one day older than the analysed GymSales commit. |
| Discussed in | [28](28-gymsales-side-of-whatsapp.md) |

**Y-09**

| Field | Value |
|---|---|
| Finding | WhatsApp message text is stored in a GymSales table |
| Explanation | The table has columns for sender, recipient, text, status, provider identifier and the Glofox location reference. |
| Repository | `gymsales` |
| File | `db/schema.rb` |
| Function/Class | `external_whatsapps` |
| Line Reference | L984-L1006 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | No clean-up job for the table was found by keyword search. |
| Discussed in | [28](28-gymsales-side-of-whatsapp.md) |

### In-app

**J-01**

| Field | Value |
|---|---|
| Finding | The Core API serves the member's notification list and leaves out marketing entries for a member who has not opted in |
| Explanation | The action loads the member, adds a marketing exclusion when the member has not opted in, and returns direct and broadcast notifications, newest first. |
| Repository | `api` |
| File | `app/Glofox/Domain/Notifications/Http/NotificationsController.php` |
| Function/Class | `search` |
| Line Reference | L46-L92 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | A second implementation exists in `push-notifications`. Which one each app version calls is client behaviour. |
| Discussed in | [29](29-in-app-deep-dive.md) |

**J-02**

| Field | Value |
|---|---|
| Finding | An automation action can create a task for staff instead of sending a message |
| Explanation | The executor builds a task with a name, a type, notes, a workflow label and a due time at the end of the day in the location's time zone. |
| Repository | `automations` |
| File | `executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/task/TaskActionExecutor.java` |
| Function/Class | `buildTaskRequest` |
| Line Reference | L75-L100 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The task type is a label. A task of type SMS or Call sends and dials nothing. |
| Discussed in | [29](29-in-app-deep-dive.md) |

**J-03**

| Field | Value |
|---|---|
| Finding | The task is posted to a task-management service whose code was not provided |
| Explanation | The client posts to a tasks path under the location and raises an error on a response outside the success range. |
| Repository | `automations` |
| File | `infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiTaskManagementClient.java` |
| Function/Class | `createTask` |
| Line Reference | L50-L72 |
| Evidence Type | Direct code implementation |
| Confidence | PARTIALLY VERIFIED |
| Limitations | What the receiving service does with a task, and whether staff are notified, is not visible. |
| Discussed in | [29](29-in-app-deep-dive.md) |

### Chat

**J-04**

| Field | Value |
|---|---|
| Finding | The support-tool sync in `notifier-pusher` sends staff and skips members |
| Explanation | A list of four staff roles is checked before anything is sent; any other user type returns early. |
| Repository | `glofox` |
| File | `packages/notifier-pusher/src/Domain/Task/IntercomUserCreate.ts` |
| Function/Class | `adminRoles`, `execute` |
| Line Reference | L16-L40 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The vendor's account settings and what it stores are outside the repositories. |
| Discussed in | [30](30-chat-deep-dive.md) |

**J-05**

| Field | Value |
|---|---|
| Finding | A live chat, chat widget, chat between members or chatbot |
| Explanation | The nearest thing found is the staff conversation view, which lists SMS messages for a member. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/conversations/service.go` |
| Function/Class | `ListConversationByUserID` |
| Line Reference | L83-L135 |
| Evidence Type | Direct code implementation |
| Confidence | NOT FOUND |
| Limitations | Keyword search of the thirteen Glofox repositories, listed in document 30, section H. Front ends were not analysed. |
| Discussed in | [30](30-chat-deep-dive.md) |

### Voice

**J-06**

| Field | Value |
|---|---|
| Finding | Staff can record a phone call on a lead: two of fifteen interaction types are calls |
| Explanation | The list of interaction types holds "called and connected" and "called and no answer" beside the types written by the send paths. |
| Repository | `api` |
| File | `app/Glofox/Domain/Interactions/InteractionIdentifier.php` |
| Function/Class | `InteractionIdentifier` |
| Line Reference | L15-L31 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | A record that a call happened. Nothing checks the member's consent for phone calls. |
| Discussed in | [31](31-voice-deep-dive.md) |

**J-07**

| Field | Value |
|---|---|
| Finding | Code that places, receives, records or measures a phone call |
| Explanation | The only voice-related code found is a capability flag in the model of a provider phone number. |
| Repository | `gopkg` |
| File | `pkg/clients/sms/domain/twilio.go` |
| Function/Class | `Capabilities` |
| Line Reference | L11-L15 |
| Evidence Type | Direct code implementation |
| Confidence | NOT FOUND |
| Limitations | Keyword search of the thirteen Glofox repositories, listed in document 31, section H. |
| Discussed in | [31](31-voice-deep-dive.md) |

### Video

**J-08**

| Field | Value |
|---|---|
| Finding | A booking for an online class gets a confirmation template that carries a join link |
| Explanation | The listener asks for the live link of the booking and, when one exists, uses the online class template in place of the standard one. |
| Repository | `api` |
| File | `app/Glofox/Domain/Transactional/Events/Listeners/SendBookingConfirmation.php` |
| Function/Class | `LIVE_EVENT_LINK`, `ONLINE_CLASS_BOOKING_CONFIRMATION` |
| Line Reference | L49-L58 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | Email only. The link also travels in booking events. |
| Discussed in | [32](32-video-deep-dive.md) |

**J-09**

| Field | Value |
|---|---|
| Finding | The join link is protected by a hash that has no expiry and no random part |
| Explanation | The token is a hash of the class identifier, the member identifier and one shared secret. |
| Repository | `api` |
| File | `app/Glofox/Domain/Events/Generators/OnlineEventUrlGenerator.php` |
| Function/Class | `generateToken` |
| Line Reference | L46-L51 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | What the receiving service checks is not visible. Read from code; not tested. The same formula is written in three other places; see J-23. |
| Discussed in | [14](14-security-and-compliance.md) |

**J-10**

| Field | Value |
|---|---|
| Finding | A live class link service exists as a topic, a queue, a function and a gateway |
| Explanation | The queue takes ten class and booking event names from three topics and allows three receives; the gateway has a request check on a signature header. |
| Repository | `gf-app-infra` |
| File | `modules.tf` |
| Function/Class | `lcl_sqs_queues`, `lcl_lambda`, `lcl_apigateway` |
| Line Reference | L881-L946 |
| Evidence Type | Infrastructure definition |
| Confidence | PARTIALLY VERIFIED |
| Limitations | The service's code was not provided. No alarm for the queue or the function was found. |
| Discussed in | [32](32-video-deep-dive.md) |

**J-21**

| Field | Value |
|---|---|
| Finding | A video on an announcement must be a YouTube address |
| Explanation | The validation rules hold a pattern for the two YouTube domains and messages for a missing or malformed address. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/announcements/validation/upsert/rules.go` |
| Function/Class | `youtubeDomainsPattern` |
| Line Reference | L12-L21 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The address is stored. Nothing is uploaded or played by Glofox code. |
| Discussed in | [22](22-announcements-and-supporting-capabilities.md) |

**J-23**

| Field | Value |
|---|---|
| Finding | A debug log line writes the text that is hashed for a join link, shared secret included |
| Explanation | Before hashing, the controller formats the class identifier, the member identifier and the secret into a debug message. |
| Repository | `glofox` |
| File | `packages/booking-api/src/API/Controller/GympassWebhookController.ts` |
| Function/Class | `liveStreamServiceSalt` |
| Line Reference | L269 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The production deployment file sets the log level to info and the development one to debug. No log was inspected. |
| Discussed in | [14](14-security-and-compliance.md) |

### Forms

**J-11**

| Field | Value |
|---|---|
| Finding | The agreements service sends a document at the provider with the provider's own emails switched off |
| Explanation | The request sets a silent flag to the opposite of the setting for sending emails. |
| Repository | `gopkg` |
| File | `cmd/electronic-agreements/drivers/document/pandadoc/document.go` |
| Function/Class | `Send` |
| Line Reference | L287-L292 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The setting is false in all thirteen stage files; the running value was not observed. |
| Discussed in | [33](33-forms-deep-dive.md) |

**J-12**

| Field | Value |
|---|---|
| Finding | The provider email setting is false in the production stage file |
| Explanation | The stage file sets the provider email switch to false. |
| Repository | `gopkg` |
| File | `infra/configs/plat.json` |
| Function/Class | `EA_PANDADOC_SEND_EMAILS` |
| Line Reference | L34 |
| Evidence Type | Configuration |
| Confidence | CONFIRMED |
| Limitations | A configuration file, not observed runtime state. |
| Discussed in | [33](33-forms-deep-dive.md) |

**J-13**

| Field | Value |
|---|---|
| Finding | The link in a signature email is a public redirect with identifiers and no token |
| Explanation | The generator builds the address of the redirect route and adds the member, location and document identifiers and an optional reference as query values. |
| Repository | `api` |
| File | `app/Glofox/Domain/ElectronicAgreements/Services/AgreementRedirectUrlGenerator.php` |
| Function/Class | `generate` |
| Line Reference | L23-L44 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | What the viewer or the provider's page asks of a visitor was not visible. Not tested. |
| Discussed in | [14](14-security-and-compliance.md) |

**J-14**

| Field | Value |
|---|---|
| Finding | Provider webhooks are verified by the agreements service, after an unverified listener has queued them |
| Explanation | The queue handler validates the signature taken from the forwarded request before it handles the events. |
| Repository | `gopkg` |
| File | `cmd/electronic-agreements/usecases/events/pandadoc/event_handler.go` |
| Function/Class | `HandleWebhookReceived`, `ValidateSignature` |
| Line Reference | L96-L126 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The listener itself checks nothing; each consumer must. |
| Discussed in | [33](33-forms-deep-dive.md) |

**J-15**

| Field | Value |
|---|---|
| Finding | A child's signature request is emailed to the parent when a flag is on for the location |
| Explanation | The listener checks whether the user is a child and whether the flag is on, then sends a separate template to the parent. |
| Repository | `api` |
| File | `app/Glofox/Domain/Transactional/Events/Listeners/SendSignatureRequestMessage.php` |
| Function/Class | `sendChildAgreementToParent` |
| Line Reference | L76-L172 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The flag's value per location is runtime data. |
| Discussed in | [33](33-forms-deep-dive.md) |

**J-16**

| Field | Value |
|---|---|
| Finding | A location keeps a wording for SMS marketing consent as one of its terms texts |
| Explanation | The description of the type says it is shown when a member gives consent to receive SMS marketing. |
| Repository | `api` |
| File | `app/Model/TermsCondition.php` |
| Function/Class | `get_type_desc` |
| Line Reference | L79-L92 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | No link from a consent record to the version of the wording shown was found. |
| Discussed in | [07](07-consent-management-deep-dive.md) |

**J-17**

| Field | Value |
|---|---|
| Finding | A location's registration questions are a free list on the location record |
| Explanation | The location schema declares the questions as an array with no further structure. |
| Repository | `api` |
| File | `app/Model/Branch.php` |
| Function/Class | `questions` |
| Line Reference | L248-L249 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The kinds of question are decided by a front end that was not analysed. |
| Discussed in | [33](33-forms-deep-dive.md) |

**J-18**

| Field | Value |
|---|---|
| Finding | The bot check for forms is a separate route that no form route requires |
| Explanation | The controller verifies a token and answers success. The verifier class is used by this controller only. |
| Repository | `api` |
| File | `app/Glofox/Domain/Recaptcha/Http/RecaptchaVerificationController.php` |
| Function/Class | `__invoke` |
| Line Reference | L23-L32 |
| Evidence Type | Direct code implementation |
| Confidence | PARTIALLY VERIFIED |
| Limitations | The front ends that would call it first were not analysed. |
| Discussed in | [14](14-security-and-compliance.md) |

**J-19**

| Field | Value |
|---|---|
| Finding | A cancellation request produces an email with the location in copy |
| Explanation | The executor reads the location's settings and adds its email address as a copy recipient before the content is filled in. |
| Repository | `automations` |
| File | `executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/instant_actions/EmailInstantActionExecutor.java` |
| Function/Class | `getMessage` |
| Line Reference | L43-L50 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | The main recipient is the member; see the base executor. The template is a fixed file. |
| Discussed in | [33](33-forms-deep-dive.md) |

**J-20**

| Field | Value |
|---|---|
| Finding | The publisher of the two cancellation-request commands |
| Explanation | The queue definition filters on the two command names. No analysed code publishes them. |
| Repository | `gf-app-infra` |
| File | `modules.tf` |
| Function/Class | `automations_instant_actions_sqs` |
| Line Reference | L1596-L1609 |
| Evidence Type | Infrastructure definition |
| Confidence | NOT FOUND |
| Limitations | The names occur only in `automations` and in this definition; see document 33, section H, row 5. |
| Discussed in | [33](33-forms-deep-dive.md) |

**J-22**

| Field | Value |
|---|---|
| Finding | The agreements queues have alarms for age, depth and dead-letter messages |
| Explanation | Four alarm modules cover the two agreement queues and their dead-letter queues. |
| Repository | `gf-cloudwatch-alarms` |
| File | `modules.tf` |
| Function/Class | `ea-agreements-queue-alarms` |
| Line Reference | L2159-L2211 |
| Evidence Type | Infrastructure definition |
| Confidence | CONFIRMED |
| Limitations | An alarm definition, not evidence that an alarm fires or is watched. |
| Discussed in | [24](24-messaging-infrastructure-and-alerting.md) |

### Meeting context

These records come from the meeting transcript of 16 December 2026. A transcript is context, not proof of implementation. Where code supports or contradicts a statement, the explanation says so.

**N-01**

| Field | Value |
|---|---|
| Finding | The monolith no longer uses SendGrid directly |
| Explanation | Said in the meeting. The SMTP fallback in M-09 is still present in code. |
| Repository | Not applicable |
| File | Meeting transcript, not stored in a repository |
| Function/Class | Not applicable |
| Line Reference | Not applicable |
| Evidence Type | Meeting transcript |
| Confidence | CONTEXT ONLY |
| Limitations | Contradicted by M-09 for the fallback path. |
| Discussed in | [00](00-executive-summary.md) |

**N-02**

| Field | Value |
|---|---|
| Finding | WhatsApp reuses another product's integration and may be rebuilt |
| Explanation | Said in the meeting. Consistent with W-01. |
| Repository | Not applicable |
| File | Meeting transcript, not stored in a repository |
| Function/Class | Not applicable |
| Line Reference | Not applicable |
| Evidence Type | Meeting transcript |
| Confidence | CONTEXT ONLY |
| Limitations | Plans are not visible in code. |
| Discussed in | [06](06-whatsapp-deep-dive.md) |

**N-03**

| Field | Value |
|---|---|
| Finding | One Twilio sub-account per location |
| Explanation | Said in the meeting. Supported by S-07. |
| Repository | Not applicable |
| File | Meeting transcript, not stored in a repository |
| Function/Class | Not applicable |
| Line Reference | Not applicable |
| Evidence Type | Meeting transcript |
| Confidence | CONFIRMED |
| Limitations | None. |
| Discussed in | [09](09-provider-integrations.md) |

**N-04**

| Field | Value |
|---|---|
| Finding | A move to one SendGrid account per location has been considered |
| Explanation | Said in the meeting. |
| Repository | Not applicable |
| File | Meeting transcript, not stored in a repository |
| Function/Class | Not applicable |
| Line Reference | Not applicable |
| Evidence Type | Meeting transcript |
| Confidence | CONTEXT ONLY |
| Limitations | No code for it was found. |
| Discussed in | [21](21-ips-template-prefill-glofox.md) |

**N-05**

| Field | Value |
|---|---|
| Finding | Decision records, Confluence pages and Miro boards exist |
| Explanation | Said in the meeting. |
| Repository | Not applicable |
| File | Meeting transcript, not stored in a repository |
| Function/Class | Not applicable |
| Line Reference | Not applicable |
| Evidence Type | Meeting transcript |
| Confidence | CONTEXT ONLY |
| Limitations | Not provided; not fetched. |
| Discussed in | [17](17-unknowns-and-gaps.md) |

**N-06**

| Field | Value |
|---|---|
| Finding | SMS credit billing is manual |
| Explanation | Said in the meeting. |
| Repository | Not applicable |
| File | Meeting transcript, not stored in a repository |
| Function/Class | Not applicable |
| Line Reference | Not applicable |
| Evidence Type | Meeting transcript |
| Confidence | CONTEXT ONLY |
| Limitations | Billing and invoicing code was not found in the analysed repositories. |
| Discussed in | [21](21-ips-template-prefill-glofox.md) |

## How the references were checked

Every file path and line range in this package, including the records above, was checked mechanically against the repositories at the pinned commits: the path must exist with the same letter case, and the file must be at least as long as the last line cited. The symbol named in each record was then compared with the cited lines. Where a record cites a few lines in the middle of a long function, the function's name is declared on an earlier line. The method and its results are in the [README](README.md).
