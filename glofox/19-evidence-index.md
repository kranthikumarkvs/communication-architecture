# 19 — Evidence index

A central list of the findings that matter most, each tied to one primary source. The deep dives carry many more references; this index is the short list to check first.

## How to read an entry

Each record uses the same nine fields.

| Field | Meaning |
|---|---|
| Finding | The statement being supported |
| Explanation | What the source shows |
| Repository | One of the five analysed repositories |
| File | Path inside that repository |
| Function/Class | The symbol to look for |
| Line Reference | Lines at the pinned commit (see the [README](README.md)) |
| Evidence Type | Direct code implementation, Configuration, Automated test, Infrastructure definition, Documentation, or Meeting transcript |
| Confidence | CONFIRMED, PARTIALLY VERIFIED, CONTEXT ONLY or NOT FOUND |
| Limitations | What this source does not prove |

To open a source: join Repository and File under the `glofoxinc/` folder and go to the line range.

## Summary

97 records.

| Confidence | Records |
|---|---|
| CONFIRMED | 86 |
| PARTIALLY VERIFIED | 5 |
| CONTEXT ONLY | 5 |
| NOT FOUND | 1 |

| Evidence type | Records |
|---|---|
| Direct code implementation | 84 |
| Configuration | 1 |
| Automated test | 1 |
| Infrastructure definition | 3 |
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
| W-01 | WhatsApp | WhatsApp is sent through the GymSales HTTP API | CONFIRMED | [06](06-whatsapp-deep-dive.md) |
| W-02 | WhatsApp | One function orchestrates a WhatsApp send with soft skips | CONFIRMED | [06](06-whatsapp-deep-dive.md) |
| W-03 | WhatsApp | A monthly allowance is reserved before each send | CONFIRMED | [06](06-whatsapp-deep-dive.md) |
| W-04 | WhatsApp | The idempotency key is new for each handler run | CONFIRMED | [12](12-reliability-and-error-handling.md) |
| W-05 | WhatsApp | The session window is reported, not enforced | CONFIRMED | [06](06-whatsapp-deep-dive.md) |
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
| R-03 | Reliability | Dead-letter queues and attempt limits for the communications queues | NOT FOUND | [17](17-unknowns-and-gaps.md) |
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
| K-05 | Cross-repository | A `notifier-pusher` service consumes many platform events | PARTIALLY VERIFIED | [17](17-unknowns-and-gaps.md) |
| K-06 | Cross-repository | One GitHub team owns the `communications` repository | CONFIRMED | [17](17-unknowns-and-gaps.md) |
| O-01 | Other capabilities | In-app announcements are served by `communications` from the monolith's collection | CONFIRMED | [22](22-announcements-and-supporting-capabilities.md) |
| O-02 | Other capabilities | Content moderation is an internal route backed by Azure OpenAI | CONFIRMED | [22](22-announcements-and-supporting-capabilities.md) |
| L-01 | Templates | Transactional email templates have defaults and per-location overrides | CONFIRMED | [20](20-communication-templates-deep-dive.md) |
| L-02 | Templates | Automation email templates are stored by `automations` | CONFIRMED | [20](20-communication-templates-deep-dive.md) |
| L-03 | Templates | `automations` and `communications` keep separate token lists | CONFIRMED | [20](20-communication-templates-deep-dive.md) |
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
| Limitations | SNS subscriptions and filter policies that feed the queues are infrastructure and were not provided. |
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
| Limitations | The consumer that turns the event into a Twilio call is not in the analysed repositories. |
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
| Limitations | Network exposure of the service is not visible in code. |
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
| Limitations | The provider behind GymSales is not visible. |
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
| Finding | The session window is reported, not enforced |
| Explanation | A function returns the latest inbound time for display; the send path does not call it. |
| Repository | `communications` |
| File | `cmd/communications/internal/usecases/whatsapp/conversations/service.go` |
| Function/Class | `MessagingWindow` |
| Line Reference | L114-L122 |
| Evidence Type | Direct code implementation |
| Confidence | CONFIRMED |
| Limitations | None. |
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
| Limitations | Gateway-level authentication, if any, is not visible. |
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
| Limitations | Encryption at rest is an infrastructure property not visible in code. |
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
| Finding | Dead-letter queues and attempt limits for the communications queues |
| Explanation | No definition exists in the five repositories. A comment in a local script for another service mentions a deployed dead-letter queue. |
| Repository | `automations` |
| File | `docker/localstack/automations.sh` |
| Function/Class | local set-up script |
| Line Reference | L9-L33 |
| Evidence Type | Documentation |
| Confidence | NOT FOUND |
| Limitations | Not found for `communications`. Infrastructure definitions were not provided. |
| Discussed in | [17](17-unknowns-and-gaps.md) |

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
| Confidence | PARTIALLY VERIFIED |
| Limitations | Only the contract is visible. The service's code was not provided. |
| Discussed in | [17](17-unknowns-and-gaps.md) |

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
