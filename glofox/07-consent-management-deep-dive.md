# 07 — Consent management deep dive

Confidence for this document: CONFIRMED unless a row says otherwise.

**Update of 18 December 2026.** Reading the added repositories found two more writers of consent, a third place where consent values are held, and the consumers of the `CONSENT_UPDATED` event. Section C.5 and the limitations table are extended. The two-store model described below is unchanged.

This document describes mechanisms that exist in code. It does not state that the platform complies with GDPR, TCPA, CAN-SPAM, PECR or any other regulation.

## A. Functional overview

**What it does.** Records, per member, whether each communication channel may be used for each purpose; decides at send time whether a message may go; keeps a history of changes with who made them and from which IP address; and lets each location follow a regional consent schema.

**The model in one table.**

| Concept | Values | Evidence |
|---|---|---|
| Channel | email, sms, push_notification, phone_call, whatsapp | `communications/cmd/communications/internal/model/consent_schema.go:L12-L17` |
| Purpose | marketing, transactional, mixed | `communications/cmd/communications/internal/model/consent_schema.go:L24-L28` |
| Schema | A named set of channels, each with purposes, a default status and the consent text shown to members and to staff | `communications/cmd/communications/internal/model/consent_schema.go:L44-L61` |
| Default schema | Used when a location has no schema assigned. Email, SMS, phone call: marketing default off. Push: marketing default **on**. WhatsApp: mixed, default off | `communications/cmd/communications/internal/model/consent_schema.go:L63-L108` |
| Legacy flag (`v2_consent`) | One boolean per channel, kept so older clients and the Core API keep working | `communications/cmd/communications/internal/model/user_consent.go:L9-L27` |

**"Mixed"** means one consent covers both marketing and transactional messages on that channel. It exists because some sender types (US A2P 10DLC, WhatsApp) use one sender for both. **"Split"** means separate marketing and transactional consents.

**Regional schemas.** A new location gets a schema from its country, with one corporate exception:

| Country | Schema identifier |
|---|---|
| Poland | `poland-v1` |
| New Zealand, one named corporate group only | `nz-shortcodes-v1` |
| United States | `us-tollfree-v2` |
| Canada | `ca-tollfree-v1` |
| Netherlands, France | `standard-phonecall-v1` |
| Everything else | `standard-v1` |

Evidence: `communications/cmd/communications/internal/usecases/consent/service.go:L105-L110`, `communications/cmd/communications/internal/usecases/consent/service.go:L132-L150`. The schema documents themselves are data in the `consent_schemas` collection and were not inspected.

**Who uses it.** Members (app and web portal) and staff (dashboard) change consent through the Core API. Senders (`communications`, `automations`, Horus) read consent status before sending.

## B. Technical architecture

Consent has **two stores and one decision service**.

| Component | Role | Evidence |
|---|---|---|
| Core API consent endpoint | The write entry point: `PATCH /2.2/members/:id/consent` | `api/app/Config/routes/2.2/members.php:L33-L44` |
| Core API consent service | Calls `communications` first, then stores one `active` boolean per channel on the member | `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L75-L109` |
| `communications` consent service | Resolves purposes against the schema, stores purposes and history | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L180-L208` |
| Status resolver | The send-time decision | `communications/cmd/communications/internal/usecases/consent/consent_status_resolver.go:L44-L74` |
| Location consent service | Assigns and changes a location's schema | `communications/cmd/communications/internal/usecases/consent/location_consent_service.go:L19-L43` |
| Consent consumer | Runs the bulk update after a schema change | `communications/cmd/communications/internal/queue/consent_consumer.go:L15-L18`, `communications/cmd/communications/internal/usecases/consent/consumer_handler.go:L27-L36` |
| Core API command handler | Applies `UpdateUserConsentCommandV1` to the member record | `api/app/Glofox/Domain/AsyncEvents/Handlers/UpdateUserConsentCommandHandler.php:L11-L33` |

| Store | Database | Holds | Evidence |
|---|---|---|---|
| `users.consent.<channel>.active` | Core API DB | One boolean per channel, plus the older `receive_marketing` flag | `communications/cmd/communications/internal/model/member.go:L52-L58` |
| `user_consents` | Communications DB | Purposes per channel, plus `v2_consent` | `communications/cmd/communications/internal/model/user_consent.go:L9-L27` |
| `user_consents_history` | Communications DB | Every change: consent snapshot, schema ID, IP addresses, updated-by, source, timestamps | `communications/cmd/communications/internal/model/user_consent_history.go:L9-L27` |
| `consent_schemas` | Communications DB | Schema definitions | `communications/cmd/communications/internal/model/consent_schema.go:L167-L169` |
| `location_consent_schemas` and history | Communications DB | Which schema each location uses | `communications/cmd/communications/internal/model/location_consent_schema.go:L9-L21` |

```mermaid
flowchart LR
    MEMBER["Member app or web portal"]
    STAFF["Dashboard staff"]
    subgraph api["api - Core API"]
        EP["PATCH members consent"]
        CSV3["ConsentServiceV3"]
        CMDH["UpdateUserConsent handler"]
    end
    subgraph communications
        CAPI["consent internal API"]
        CSVC["consent service"]
        RES["status resolver"]
        LSVC["location consent service"]
        BULK["consent consumer<br/>bulk job"]
    end
    USERS[("Core DB<br/>users.consent")]
    UC[("Communications DB<br/>user_consents, history, schemas")]
    SENDERS["communications send paths<br/>automations, Horus"]
    TOPIC(["SNS commands topic"])

    MEMBER --> EP
    STAFF --> EP
    EP --> CSV3 --> CAPI --> CSVC --> UC
    CSV3 --> USERS
    SENDERS --> RES
    RES --> USERS
    RES --> UC
    LSVC --> TOPIC --> BULK --> CSVC
    BULK --> TOPIC --> CMDH --> USERS
```

## C. End-to-end workflow

### C.1 A member or staff user changes consent

| # | What happens | Evidence |
|---|---|---|
| 1 | Client calls the Core API consent endpoint | `api/app/Config/routes/2.2/members.php:L33-L44` |
| 2 | Core API sends the requested consent to `communications` (`PUT /communications-internal/v1/users/{userId}/consents`) | `api/app/Glofox/Domain/Communications/Services/CommunicationsClient.php:L134-L148` |
| 3 | `communications` loads the location's schema and the member's current consent | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L180-L191` |
| 4 | Requester check, **only if the request is flagged for permission validation**: opt-in only by the member or a super-admin; opt-out by the member or any staff user. No non-test code in this commit sets the flag, so the check does not run on this path (see "Who may change consent" below) | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L232-L236`, `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L363-L377`, `communications/cmd/communications/internal/usecases/consent/req.go:L21` |
| 5 | Final value per purpose: the request wins, then the current value, then the schema default | `communications/cmd/communications/internal/usecases/consent/consent_resolver.go:L84-L94` |
| 6 | When the location has a non-default schema, the result and a history record are saved. With the default schema **nothing is saved** in `communications` | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L217-L230` |
| 7 | The response carries `v2_consent` per channel. Core API stores it as `active` on the member, then publishes a consent event | `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L79-L103`, `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L119-L136` |

Step 6 means that for a location on the default schema the only record is the Core API boolean, and the history collection receives nothing from this path.

**Failures are invisible to the caller.** The Core API wrapper catches any exception from its consent handler, logs it and returns the unchanged member (`api/app/Glofox/Domain/Users/Services/Consent/SetConsentService.php:L84-L92`). The controller then answers 204 with an empty body whatever happened (`api/app/Glofox/Domain/Users/Http/MembersConsentController.php:L16-L25`). A client cannot tell a stored change from a failed one without reading the consent back.

### Who may change consent

| Request format | Rule applied | Evidence |
|---|---|---|
| Older boolean format (one `active` per channel) | Allowed when the requester is the member, a super-admin, an integrator, a kiosk or registration request, or an admin or receptionist who is **not** turning email or SMS on. Requests whose `User-Agent` header contains a Twilio or Mailchimp marker are also allowed | `api/app/Glofox/Domain/Users/Validation/SetConsentValidator.php:L27-L42`, `api/app/Glofox/Domain/Users/Validation/SetConsentValidator.php:L44-L55`, `api/app/Glofox/Domain/Users/Validation/SetConsentValidator.php:L83-L99`, `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV2.php:L68-L73` |
| Newer purposes format | No requester rule found in the Core API handler. The route requires permission to view the member | `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L75-L109`, `api/app/Config/routes/2.2/members.php:L33-L44` |
| Inside `communications` | A rule exists in code but is not activated (step 4) | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L320-L339` |

Two things to check with the owning team: the staff rule in the older format covers only email and SMS, and the Twilio and Mailchimp exemptions rest on a request header that any caller can set.

### C.2 Send-time decision

Each sender asks a different question of a different store. This is the least uniform part of the platform.

| Sender | Marketing message | Transactional message | Source of truth | Evidence |
|---|---|---|---|---|
| Email, `communications` | `consent.email.active` if set, else `receive_marketing` | Not checked | Core API member record | `communications/cmd/communications/internal/model/member.go:L168-L184` |
| SMS, `communications` | Marketing status from the resolver | Resolver (see C.3) | Merged: Core API + `user_consents` | `communications/cmd/communications/internal/usecases/sendsms/service.go:L237-L260` |
| WhatsApp, `communications` | Marketing status from the resolver | Resolver | Merged | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L673-L692` |
| Push, `communications` | `receive_marketing` **or** `consent.push.active` | Not checked | Core API member record | `communications/cmd/communications/internal/usecases/sendpush/service.go:L307-L314` |
| Push group message, `push-notifications` | Same two fields, as a database filter, unless the caller sets `overwriteMarketing` | Not checked | Core DB `users` | `communications/cmd/push-notifications/interfaces/notification_users_repository.go:L378-L391` |
| `automations`, all channels | Calls the consent-status API before publishing | Calls it for SMS and WhatsApp; skips it for email and push | `communications` API | `automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/consent/MessagingConsentChecker.java:L58-L74` |
| Horus legacy SMS | Bulk consent-status call per send | Same call with purpose transactional | `communications` internal API | `horus/app/src/messages/types/messageableUserFilter.ts:L67-L87` |

`automations` fails closed: if the consent call fails or returns nothing, the message is not sent (`automations/executors/src/main/java/com/glofox/automations/executors/application/commands/actions/execute/action_executors/consent/MessagingConsentChecker.java:L58-L74`).

Email and push have a difference worth noticing: for email an explicit `consent.email.active=false` overrides `receive_marketing=true`; for push either flag being true is enough.

### C.3 How the resolver decides

The resolver first merges the two stores. For the marketing purpose the Core API value wins; other purposes come from `user_consents` (`communications/cmd/communications/internal/model/user_consent.go:L161-L196`, `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L92-L105`).

```mermaid
flowchart TD
    A{"Location has a<br/>non-default schema?"}
    A -- no --> B{"Channel is SMS?"}
    B -- no --> C["transactional = true<br/>marketing = member's marketing status"]
    B -- yes --> D{"Location has a mixed<br/>messaging service?"}
    D -- yes --> E["transactional = marketing status<br/>marketing = marketing status"]
    D -- no --> C
    A -- yes --> F{"Channel schema is<br/>split or mixed?"}
    F -- yes --> G["transactional = member's transactional status<br/>marketing = member's marketing status"]
    F -- no --> H["transactional = true<br/>marketing = member's marketing status"]
```

Evidence: `communications/cmd/communications/internal/usecases/consent/consent_status_resolver.go:L104-L166`. A channel or purpose missing from the member's merged consent resolves to false (`communications/cmd/communications/internal/usecases/consent/consent_status_resolver.go:L201-L213`).

### C.4 Assigning or changing a location's schema

| # | What happens | Evidence |
|---|---|---|
| 1 | Internal API call creates the location's schema, chosen by country | `communications/cmd/communications/internal/usecases/consent/location_consent_service.go:L19-L43` |
| 2 | Assignment and a history row are stored; a `PERFORM_LOCATION_CONSENT_UPDATE` command is published | `communications/cmd/communications/internal/usecases/consent/location_consent_service.go:L97-L129` |
| 3 | The consent consumer picks it up: one message at a time, two-hour visibility timeout | `communications/cmd/communications/internal/queue/consent_consumer.go:L15-L18` |
| 4 | The bulk job pages through the location's members with a worker pool (8 workers), recalculates consent, and posts start, completion and error messages to Slack. A feature flag can stop it | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L500-L560`, `communications/cmd/communications/init.go:L64-L76` |
| 5 | For each member it publishes `UpdateUserConsentCommandV1`, which the Core API consumes to update `active` | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L440-L463`, `communications/cmd/communications/internal/usecases/consent/publisher.go:L26-L56` |

Changing a schema from split to mixed is rejected; mixed to split, and no change, skip the background job (`communications/cmd/communications/internal/usecases/consent/location_consent_service.go:L388-L409`).

### C.5 Other writers of consent

Inbound SMS keywords, inbound WhatsApp keywords and unsubscribe links all end in the same Core API consent endpoint. They are described in [08](08-communication-preferences.md).

Three more writers were found on 18 December 2026, and they do not behave the same way.

| Writer | What it writes | Path it takes | Evidence |
|---|---|---|---|
| Mailing-list webhook in the Core API | Email consent only: on for a "subscribe" event at the mailing-list provider, off for an "unsubscribe". Applied to every member with that email address whose location uses that list. The source is recorded as the provider | A Core API webhook route, then the Core API consent service. The call is checked by a signature, or by a shared secret in the address for lists that have no signing secret yet | `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L24-L77`, `api/app/Glofox/Domain/Webhooks/Http/Requests/MailchimpWebhookRequest.php:L38-L82` |
| Mailing-list bulk sync in `notifier-pusher` | Email consent only, as one boolean: true when the mailing-list provider reports the address as subscribed, false otherwise. Members are matched by email address | The Core API consent endpoint, with a service token. A failure is logged as a warning and not retried. No publisher of the event that starts this sync was found in the analysed repositories | `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L108-L202`, `glofox/packages/notifier-pusher/src/Infra/Http/MemberConsentHttpClient.ts:L14-L29` |
| Registration in the `users` service | Consent from the registration request, or the defaults of the location's schema when the request has none | The member record first, then the internal consent route of `communications`. The second step is treated as not fatal: when it fails the member is saved and only a log line records it | `users/cmd/users/internal/consent/service.go:L43-L53`, `users/cmd/users/internal/consent/internal/postsave/v2_post_save_handler.go:L29-L40`, `users/cmd/users/internal/aggregation/service.go:L178-L186` |

Points to keep in mind:

- Both mailing-list paths have the same effect: an unsubscribe made at the mailing-list provider becomes an email opt-out in Glofox, and a subscribe there turns email consent **on**. The webhook does it as soon as the provider calls. The bulk sync does it when an "integration updated" event with the action "sync users" arrives, and no publisher of that action was found. The bulk sync sends the older one-boolean format; which requester rule in "Who may change consent" it falls under was not traced. The whole link is described in [26](26-notifier-pusher-and-horus-sms.md), section E.
- The `users` registration path saves the member record first and calls `communications` second, the reverse of the Core API consent endpoint, and its failure handling leaves the same drift described in the limitations. Whether this implementation serves production registrations is not determinable: the production route table sends `/2.0/register` to the Core API. See [27](27-users-auth-and-audience-services.md), section B.2.
- GymSales sends a consent notice of its own before the first WhatsApp message to a recipient. It records nothing in either Glofox store. See [28](28-gymsales-side-of-whatsapp.md), section D.

### C.6 Copies and consumers of consent outside the two stores

| What | Where | What it is used for | Evidence |
|---|---|---|---|
| A third copy of the marketing consent flags for email, SMS and push | A `user_consents` table that `member-aggregate` queries through its analytics query engine | Shown with audience members and used for the "reachable" count. It does not decide a send | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L181-L185`, `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L379-L396` |
| `CONSENT_UPDATED` event, from `users` | Carries email, SMS and push only. Phone-call and WhatsApp consent are not in it | Published for a new registration that has consent channels | `users/cmd/users/internal/notifications/internal/mapper/consent.go:L12-L24`, `users/cmd/users/internal/notifications/service.go:L38-L54` |
| `CONSENT_UPDATED` event, consumed by `notifier-pusher` | The whole member record is posted to GymSales when a GymSales integrator exists for the namespace; partners that subscribed receive the event on their webhook | Keeps other systems in step | `glofox/packages/notifier-pusher/src/Domain/Handler/DependencyInjection.ts:L658-L662`, `glofox/packages/notifier-pusher/src/Domain/Task/TriageV2GenericWebhookForwarder.ts:L75-L94` |
| `CONSENT_UPDATED` event, on a queue named for CRM integrations | The consumer is not in the analysed repositories | Unknown | `gf-app-infra/modules.tf:L2414-L2427` |

How the third copy is filled, and how old it can be, is not found in the analysed repositories ([17](17-unknowns-and-gaps.md), gap §20). Its "reachable" count treats a missing consent row as consent, which the send-time rules do not all do, so the count shown for an audience can be higher than the number actually sent.

## D. Sequence diagrams

### D.1 Consent update

```mermaid
sequenceDiagram
    autonumber
    participant U as Member or staff client
    participant A as Core API
    participant C as communications consent service
    participant M as Communications DB
    participant D as Core DB
    participant E as SNS events topic
    U->>A: PATCH members id consent
    A->>C: PUT internal users id consents
    C->>C: load schema, current consent
    C->>C: resolve purposes, derive v2_consent
    opt location has a non-default schema
        C->>M: upsert user_consents
        C->>M: insert user_consents_history
    end
    C-->>A: consent with v2_consent per channel
    A->>D: update users.consent.channel.active
    A->>E: consent event
    A-->>U: updated consent
```

### D.2 Send-time check for an automation SMS

```mermaid
sequenceDiagram
    participant A as automations
    participant C as communications API
    participant K as Core API
    participant M as Communications DB
    participant S as SNS commands topic
    participant W as communications consumer
    A->>C: GET users id consent-status
    C->>K: GET member
    C->>M: find user_consents, location schema
    C-->>A: status per channel and purpose
    alt consent present
        A->>S: SendSMSV1
        S-->>W: via queue
        W->>W: same check again in the send path
    else missing, false or call failed
        A->>A: skip, fail closed
    end
```

### D.3 Schema change and bulk update

```mermaid
sequenceDiagram
    participant O as Operator or internal tool
    participant L as location consent service
    participant S as SNS commands topic
    participant B as consent consumer
    participant K as Core API
    participant X as Slack
    O->>L: POST or PATCH internal locations id schemas
    L->>L: store assignment and history
    L->>S: PERFORM_LOCATION_CONSENT_UPDATE
    S-->>B: via update-location-consent queue
    B->>X: job started
    loop members of the location, paged
        B->>B: recalculate and persist
        B->>S: UpdateUserConsentCommandV1
        S-->>K: via api queue, update active flags
    end
    B->>X: job completed or failed
```

## E. Implementation walkthrough

### APIs

| Route | Caller | Auth | Evidence |
|---|---|---|---|
| `GET /communications/v1/locations/{locationId}/schemas` | Clients | JWT with role | `communications/cmd/communications/internal/usecases/consent/apihandler.go:L26-L36` |
| `GET /communications/v1/users/{userId}/consents` | Clients | JWT with role | same |
| `GET /communications/v1/users/{userId}/consent-status` | Clients | JWT with role | same |
| `GET /communications-internal/v1/users/{userId}/consent-status` | `automations` | API key | `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/clients/GlofoxApiCommunicationsClient.java:L48-L72`, `automations/.circleci/deployment-config/automations/platform.tfvars:L60` |
| `POST /communications-internal/v1/users/consent-status/retrieve` | Horus | API key | `horus/app/src/common/http/communicationsHttpClient.ts:L73` |
| `PUT` and `POST /communications-internal/v1/users/{userId}/consents` | Core API | API key | `communications/cmd/communications/internal/usecases/consent/apihandler.go:L51-L71` |
| `POST` and `PATCH /communications-internal/v1/locations/{locationId}/schemas` | Core API, internal tools | API key | same |
| `POST /communications-internal/v1/consents/sync` | Internal | API key | same |

### Operational commands

The `communications` binary ships command-line jobs for consent: assign a schema to a list of locations, update schemas for locations, sync user consent, and a v3 backfill. They are listed in [13](13-observability-and-operations.md). Their existence suggests migrations were run location by location; when and for whom is not in the code.

### Recommended reading order

| Step | File | Function | Purpose | Next |
|---|---|---|---|---|
| 1 | `communications/cmd/communications/internal/model/consent_schema.go:L44-L108` | `ConsentSchema`, `DefaultConsentSchema` | The model | 2 |
| 2 | `communications/cmd/communications/internal/usecases/consent/apihandler.go:L26-L71` | route registration | Surface | 3 |
| 3 | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L26-L61` | `GetUserConsentStatus` | Read path | 4 |
| 4 | `communications/cmd/communications/internal/usecases/consent/consent_status_resolver.go:L104-L166` | `ResolveSMS` and helpers | Decision rules | 5 |
| 5 | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L180-L230` | `processUserConsent`, `persistIfRequired` | Write path | 6 |
| 6 | `communications/cmd/communications/internal/usecases/consent/consent_resolver.go:L21-L94` | `ResolveConsents` and helpers | Priority rules | 7 |
| 7 | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L282-L318` | history writer | Audit trail | 8 |
| 8 | `communications/cmd/communications/internal/usecases/consent/location_consent_service.go:L97-L171` | assign and update | Location schema | 9 |
| 9 | `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L75-L109` | `handleOnUpdate` | Core API side | end |

## Limitations visible in code

| Limitation | Evidence |
|---|---|
| A failed consent update still returns 204 to the client | `api/app/Glofox/Domain/Users/Services/Consent/SetConsentService.php:L84-L92` |
| Requester rules differ by request format; the rule in `communications` is not activated | `api/app/Glofox/Domain/Users/Validation/SetConsentValidator.php:L27-L42`, `communications/cmd/communications/internal/usecases/consent/req.go:L21` |
| Two stores that can drift; a failed publish or a failed Core API write leaves them different | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L440-L463` |
| A third, read-only copy feeds audience counts. Its freshness is unknown, and it counts "no record" as consent | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L379-L396`; section C.6 |
| Registration in `users` saves the member even when the consent sync to `communications` fails | `users/cmd/users/internal/aggregation/service.go:L178-L186` |
| A mailing-list provider's webhook, and a bulk sync, can switch email consent on or off from the provider's status, as one boolean without purpose detail | `api/app/Glofox/Domain/Webhooks/Http/WebhooksController.php:L60-L73`, `glofox/packages/notifier-pusher/src/Domain/Task/IntegrationUpdated.ts:L108-L202`. Both writes go through the Core API consent service; the webhook records the provider as the source |
| The `CONSENT_UPDATED` event from `users` omits phone-call and WhatsApp consent | `users/cmd/users/internal/notifications/internal/mapper/consent.go:L12-L24` |
| No consent history from this service for locations on the default schema | `communications/cmd/communications/internal/usecases/consent/user_consent_service.go:L217-L230` |
| Email and push send paths bypass the resolver | `communications/cmd/communications/internal/model/member.go:L168-L184`, `communications/cmd/communications/internal/usecases/sendpush/service.go:L307-L314` |
| Transactional email and push are never consent-gated | `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L320-L326` |
| Marketing versus transactional is declared by the sender (`is_marketing`); nothing classifies content | `communications/vendor/github.com/glofoxinc/message-libs-go/messages/communications/sendEmailV1.go:L32-L60`, `communications/vendor/github.com/glofoxinc/message-libs-go/messages/communications/sendSMSV1.go:L28` (PARTIALLY VERIFIED: schemas read, no classifier found) |
| Push marketing consent defaults to on in the default schema | `communications/cmd/communications/internal/model/consent_schema.go:L63-L108` |
| Frequency caps, per-topic preferences | Not found by a search of the first five repositories, repeated on 18 December in `users`, `auth-v2`, `member-aggregate`, `notifier-pusher` and the login package of `glofox` |
| Quiet hours | Not part of consent. `automations` can hold an instant event trigger outside 09:00 to 20:00 location time; see [23](23-automations-send-decisions.md) |
| Consent expiry or re-confirmation | Not found in the analysed repositories |
| Country-to-schema mapping is hardcoded | `communications/cmd/communications/internal/usecases/consent/service.go:L132-L139` |
| The wording a member accepts for SMS marketing is a free text per location, kept apart from the consent record. It may be empty, and nothing links a consent record to the version of the text that was shown (second pass, 18 Dec) | `api/app/Model/TermsCondition.php:L79-L92`, `api/app/Glofox/Response/Transformers/WaiversTransformer.php:L43-L45`; [33](33-forms-deep-dive.md), section B.2 |
| The phone-call channel is recorded and never read. Nothing places calls, and a call that staff log on a lead is not checked against it (second pass, 18 Dec) | `api/app/Glofox/Domain/Interactions/Http/InteractionsController.php:L132-L201`; [31](31-voice-deep-dive.md) |
| An event for a user created in a third-party CRM carries consent. No consumer of it was found in the analysed repositories, so how such consent reaches a member record is unknown (second pass, 18 Dec) | `communications/vendor/github.com/glofoxinc/message-libs-go/messages/crmintegrations/crmIntegrationUserCreatedV1.go:L9-L49`; [33](33-forms-deep-dive.md), section B.7 |

## IPS Part C answers for consent management

| Question | Answer from code |
|---|---|
| Consent model | Channel × purpose, governed by a per-location schema selected by country. Legacy single boolean per channel kept in parallel. |
| Where stored and synced | Core DB member record (boolean per channel) and Communications DB (`user_consents`, history, schemas). Core API calls `communications` synchronously on write; `communications` sends commands back to the Core API for bulk changes. A third, read-only copy of the marketing flags is queried by `member-aggregate` for audiences; how it is filled is not in the analysed repositories. |
| Transactional or marketing | Both purposes exist. Whether transactional needs consent depends on channel, schema and, for SMS, the sender type. |
| Proof and audit | History rows with IP addresses, updated-by and source, only for locations on a non-default schema. Consent wording is stored in the schema. |
| Integrator compatibility | PARTIALLY VERIFIED. A v2 request format is mapped to v3. External integrator endpoints were not traced. Outbound: partners that subscribed receive `CONSENT_UPDATED` through `notifier-pusher`, and GymSales receives the member record on that event. Inbound: a mailing-list provider's webhook, and a bulk sync, write email consent from the provider's status. See section C.5 and [26](26-notifier-pusher-and-horus-sms.md). |
| How consent is checked at send time | Differently per sender; see C.2. |
