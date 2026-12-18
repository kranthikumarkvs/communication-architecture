# 27 — Users, authentication and audience services

*Added on 18 December 2026 from three repositories that were not part of the first analysis: `users`, `auth-v2` and `member-aggregate`. The last one holds two services, `member-aggregate` and `audiences`.*

Confidence for this document: CONFIRMED for what the code and deployment files contain. Limits are stated where a flow leaves these repositories.

## A. What this document settles

| Gap in [17](17-unknowns-and-gaps.md) | Answer |
|---|---|
| §4. How are device registrations written, and does a member keep one device or several? | The `users` service consumes the registration event and stores **one** device per member. Section B.1 |
| §4. When are `NEW_MEMBER_ADDED` and `SEND_EMAIL_FROM_TEMPLATE` published? | At registration, and for a password-reset email. Sections B.2 and B.3 |
| §6. Who marks an email as high priority? | `auth-v2`, for sign-in codes and verification codes. Section C |
| §19. How is an audience defined and resolved, and how fresh is it? | An audience is a saved set of filters. It is evaluated on every request against a separate copy of member data. How that copy is fed is still unknown. Section D |

None of these three services calls a messaging provider. They publish commands and events, and `communications` does the sending.

## B. The `users` service

| Fact | Evidence | Type |
|---|---|---|
| Owner: `@glofoxinc/users` | `users/CODEOWNERS:L1-L2` | Configuration |
| Two deployments from one code base: an API with consumers off, and a consumer for the `users-standard` queue | `users/.circleci/deployment-config/users/platform.tfvars:L4-L9`, `users/.circleci/deployment-config/users/platform.tfvars:L33`, `users/.circleci/deployment-config/users-standard-consumer/platform.tfvars:L4-L9`, `users/.circleci/deployment-config/users-standard-consumer/platform.tfvars:L30` | Infrastructure |
| The API deployment may publish to five topics, among them the `communications` commands topic | `users/.circleci/deployment-config/users/platform.tfvars:L23-L28` | Infrastructure |
| The consumer handles five event types | `users/cmd/users/main.go:L125-L147` | Direct code |

### B.1 Device registration

[05](05-push-notifications-deep-dive.md) ended at the event that `push-notifications` publishes. The rest:

| # | Step | Evidence |
|---|---|---|
| 1 | `push-notifications` publishes the device list of a member to its own topic | [05](05-push-notifications-deep-dive.md) |
| 2 | The `users-standard` queue receives `REGISTERED_DEVICES_UPDATED` from that topic | `gf-app-infra/modules.tf:L1375-L1386` |
| 3 | The handler maps the event to devices | `users/cmd/users/internal/device/internal/handler/handler.go:L26-L55` |
| 4 | **Only the first device is kept.** The code comment says one device is stored for now | `users/cmd/users/internal/device/service.go:L23-L30` |
| 5 | The device is written to the `device` field of the member document, only if this event's registration time is newer than the stored one. The comparison runs inside the database | `users/cmd/users/internal/device/internal/repository/repository.go:L40-L71` |
| 6 | An event with an empty device list clears the field | `users/cmd/users/internal/device/internal/repository/repository.go:L49-L60` |

Step 5 makes late or repeated deliveries harmless. Step 4 means a member with two phones receives push messages on one of them. The handler writes the whole event to the log at information level (`users/cmd/users/internal/device/internal/handler/handler.go:L29`).

### B.2 Registration

The service implements `POST /2.0/register` (`users/cmd/users/internal/aggregation/internal/api/routes.go:L13`).

**Routing caveat.** The production route table sends `/2.0/register` to the Core API, and the table for other environments sends it to a backend named `php-parity` whose source is not in the analysed repositories (`gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L500-L503`, `gf-routing-infra/configs/routes/apigw-routing-non-plat.tfvars:L596-L599`). Whether this implementation serves production registrations is **not determinable from the analysed repositories**. The Core API publishes the same `NEW_MEMBER_ADDED` event from its own registration code (`api/app/Controller/UsersController.php:L4089-L4095`, `api/app/Glofox/Domain/Clients/Legacy/LegacyCreateClientHandler.php:L472-L477`). What follows describes the `users` implementation.

```mermaid
flowchart TB
    R["POST /2.0/register"] --> E{"Active member with<br/>this email at this location?"}
    E -->|"yes, cannot re-register"| PR["Request a password-reset email<br/>return 'already registered'"]
    E -->|"no, or may re-register"| V["Validate. Set consent from the request<br/>or from the location's schema defaults"]
    V --> PH["Store the phone in international format"]
    PH --> S["Save the member"]
    S --> CS["Send consent to communications"]
    CS -->|"fails"| LG["Log only. Registration still succeeds"]
    CS --> EV["Publish NEW_MEMBER_ADDED and,<br/>for a new member with consent, CONSENT_UPDATED"]
    LG --> EV
    EV -->|"a publish fails"| LG2["Log only"]
```

| Topic | What the code does | Evidence |
|---|---|---|
| Existing member | A second registration by an active member who may not re-register triggers a password-reset email and returns an error | `users/cmd/users/internal/aggregation/service.go:L106-L122` |
| Consent, no consent in the request | Defaults are read from the location's consent schema in `communications` | `users/cmd/users/internal/consent/service.go:L43-L53`, `users/cmd/users/internal/consent/internal/locationschema/communications_client.go:L82-L98` |
| Consent in the request | Validated and mapped | `users/cmd/users/internal/consent/service.go:L55-L65` |
| Sync to `communications` | After the member is saved, consent is posted to the internal consent route, with the caller, the address the request came from and the source | `users/cmd/users/internal/consent/internal/postsave/v2_post_save_handler.go:L29-L40`, `users/cmd/users/internal/consent/internal/postsave/v2_post_save_handler.go:L89-L102`, `users/cmd/users/internal/consent/internal/locationschema/communications_client.go:L100-L118` |
| Sync failure | Logged. The comment says failures in this phase are not fatal | `users/cmd/users/internal/aggregation/service.go:L178-L186` |
| Phone number | Formatted to international format with the country of the member's address, or of the location. A number that does not parse is stored as an empty string. Stored in the field `communications` reads when it sends an SMS | `users/cmd/users/internal/users/phone_number.go:L10-L33`, `users/cmd/users/internal/users/phone_number.go:L37-L52`, `users/cmd/users/internal/aggregation/service.go:L159` |
| Events | `NEW_MEMBER_ADDED` with the member record; `CONSENT_UPDATED` only for a new registration that has consent channels | `users/cmd/users/internal/notifications/service.go:L38-L54`, `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L71-L94` |
| Publish failure | Logged. No retry and no outbox | `users/cmd/users/internal/notifications/service.go:L39-L52` |
| Content of `CONSENT_UPDATED` | Email, SMS and push only. Phone-call and WhatsApp consent are not in the event | `users/cmd/users/internal/notifications/internal/mapper/consent.go:L12-L24` |

`NEW_MEMBER_ADDED` is what makes `communications` send the welcome email and the staff notification (see [04](04-email-deep-dive.md)). If the publish fails here, neither is sent and nothing retries.

### B.3 Password-reset email

| Fact | Evidence |
|---|---|
| At most ten requests per member in 24 hours, counted in a cache | `users/cmd/users/internal/passwordreset/internal/ratelimit/limiter.go:L12-L15`, `users/cmd/users/internal/passwordreset/internal/ratelimit/limiter.go:L43-L57` |
| A token of 24 random bytes, valid 60 minutes. An unexpired token is reused and its expiry extended | `users/cmd/users/internal/passwordreset/service.go:L56-L75`, `users/.circleci/deployment-config/users/platform.tfvars:L79-L82` |
| The reset link contains the token as a query parameter | `users/cmd/users/internal/passwordreset/url.go:L9-L28` |
| The email is requested with a `SEND_EMAIL_FROM_TEMPLATE` command: template identifier `RESET_PASSWORD`, sender type system, three variables including the link | `users/cmd/users/internal/notifications/internal/mapper/password_reset.go:L17-L31`, `users/cmd/users/internal/notifications/internal/wire/wire.go:L12-L21` |
| The command carries no priority attribute, so it goes to the normal email queue | `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L215-L242` |
| Without a cache connection the feature is switched off with a warning | `users/cmd/users/setup/users_v2.go:L53-L63` |

This is the only message the `users` service starts (keyword search of its own code for the send commands and the provider names found nothing else). The limit of ten requests is one of two request limits found on a message trigger. The other is in the login service, which can limit second-factor sign-in attempts per user, and with them the number of sign-in code emails; the limit and its period are configuration values (`glofox/packages/auth/src/Domain/UseCase/SecondFactorAuthLogin.ts:L64-L75`, `glofox/packages/auth/src/Domain/Services/BruteForceProtectionService.ts:L33-L39`, `glofox/packages/auth/src/envSchema.ts:L60-L62`). A second alarm on the normal email queue, at 480 seconds and addressed to the users squad, fits this dependency (`gf-cloudwatch-alarms/modules.tf:L1011-L1022`).

The Core API has its own password-reset email (see [04](04-email-deep-dive.md), section C.7). Two implementations exist; which one a member triggers depends on routing.

## C. The `auth-v2` service and high-priority email

| Fact | Evidence | Type |
|---|---|---|
| Owner: `@glofoxinc/users` | `auth-v2/CODEOWNERS:L1-L2` | Configuration |
| The only topic it may publish to in production is the `communications` commands topic | `auth-v2/.circleci/deployment-config/auth-v2/platform.tfvars:L14` | Infrastructure |
| It publishes `SendEmailV1` with sender type system | `auth-v2/cmd/auth-v2/infra/publisher/email_publisher.go:L21-L36` | Direct code |

| Email | Subject in code | Priority attribute | Started by | Evidence |
|---|---|---|---|---|
| Sign-in code | "Your two-step verification code" | `message_group` = `high-priority` | Internal route, API key | `auth-v2/cmd/auth-v2/usecase/mfa/mfa.go:L69-L104`, `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48` |
| Account verification code | "Your account verification code" | The same | Public route, administrators of the location | `auth-v2/cmd/auth-v2/usecase/verificationEmail/verification_email.go:L46-L79`, `auth-v2/cmd/auth-v2/main.go:L243-L247` |
| Password changed | "Password has changed" | None | Internal route, API key | `auth-v2/cmd/auth-v2/usecase/notifications/send_change_password_notification.go:L56-L99` |

The attribute key is defined in the contract library (`auth-v2/vendor/github.com/glofoxinc/message-libs-go/grouping/grouping.go:L3-L4`). The internal routes are called by the login service (`glofox/packages/auth/src/Infra/Http/AuthV2Client.ts:L43-L45`).

### C.1 The priority path, end to end

```mermaid
flowchart LR
    LG["Login service"] -->|"internal route"| A2["auth-v2"]
    A2 -->|"SendEmailV1<br/>message_group = high-priority"| T(["communications commands topic"])
    T -->|"filter: attribute is high-priority"| PQ[["Priority email queue"]]
    T -->|"filter: attribute absent or different"| NQ[["Normal email queue"]]
    PQ --> PC["Priority consumer in communications"]
    NQ --> NC["Email consumer in communications"]
    PC --> SG["SendGrid"]
    NC --> SG
```

| Link | Evidence |
|---|---|
| Publisher sets the attribute | `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L39-L42` |
| The two subscription filters, and the flag that creates them in production | `gf-app-infra/modules.tf:L2258-L2284`, `gf-app-infra/configs/platform.tfvars:L142` |
| The priority consumer is switched on in production | `communications/.circleci/deployment-config/communications-consumer/platform.tfvars:L40`, `communications/cmd/communications/internal/runtimeflags/flags.go:L20-L30` |
| The consumer | `communications/cmd/communications/internal/queue/email_priority_consumer.go:L31-L63` |
| An alarm when the oldest priority message is 180 seconds old | `gf-cloudwatch-alarms/modules.tf:L1063-L1074` |

No other publisher of the attribute was found in the eight added repositories (keyword search). The earlier search of the first five found none. So the priority lane carries sign-in and verification codes only; password-reset, welcome and booking emails share the normal queue with campaigns.

### C.2 Where these emails get their content

The HTML is built inside `auth-v2` from three template files and passed as finished content (`auth-v2/cmd/auth-v2/usecase/mfa/mfa.go:L79-L95`, `auth-v2/cmd/auth-v2/usecase/notifications/send_change_password_notification.go:L69-L82`). The subjects and texts are fixed in English. They do not use the template system described in [20](20-communication-templates-deep-dive.md), so a location cannot edit or translate them there.

## D. `member-aggregate` and `audiences`

| Fact | Evidence | Type |
|---|---|---|
| Owner: `@glofoxinc/crm-ops` | `member-aggregate/CODEOWNERS:L1-L2` | Configuration |
| Two services in one repository | `member-aggregate/cmd/member-aggregate/main.go:L27-L30`, `member-aggregate/cmd/audiences/domain/audience_response.go:L3-L18` | Direct code |
| Both have a public prefix on the gateway | [25](25-gateway-routing-and-exposure.md) | Infrastructure |

### D.1 What an audience is

An audience is a named, saved set of filters for one location. Some are presets shared by all locations.

| Fact | Evidence |
|---|---|
| Stored in a MongoDB collection named `audiences`: location, name, description, flags for preset and workflow use, and a filter object | `member-aggregate/cmd/audiences/domain/audience_response.go:L3-L23` |
| About sixty filter fields: member or lead, membership status and type, plan dates, visits, bookings, attendances, no-shows, credits left, tags, lead source, age, gender | `member-aggregate/cmd/audiences/domain/audience_response.go:L25-L89` |
| **No consent field among the saved filters** | The same lines |
| A location sees its own audiences and the presets | `member-aggregate/cmd/audiences/repository/audiences_repository.go:L56-L64` |
| Staff routes to list, create, change and delete; internal routes to read an audience and its filters | `member-aggregate/cmd/audiences/api/audiences.go:L66-L87` |

An audience is therefore a definition, not a list of members. Nobody "is in" an audience until a request evaluates it.

### D.2 How an audience becomes a list of members

```mermaid
sequenceDiagram
    autonumber
    participant AU as automations
    participant MA as member-aggregate
    participant AS as audiences
    participant TQ as Query engine
    participant DB as Member copy and data lake
    AU->>MA: Users of location L for audience A, page n
    MA->>AS: Filters of audience A
    AS-->>MA: Filter set
    MA->>TQ: One query built from the filters
    TQ->>DB: Member rows, joined with bookings, visits and memberships
    DB-->>TQ: Rows
    TQ-->>MA: Page of members and the total count
    MA-->>AU: Members with contact details and consent flags
```

| Step | Fact | Evidence |
|---|---|---|
| Routes used by `automations` | Internal, API key: users of a location, cart abandonment, lead status, specific plans | `member-aggregate/cmd/member-aggregate/api/users.go:L98-L107` |
| Audience lookup | The filters are fetched from `audiences` on each request and merged into the request | `member-aggregate/cmd/member-aggregate/usecase/users_finder.go:L45-L75` |
| The service only reads | It opens a query-engine connection and three HTTP clients. No writer, queue consumer or import was found in the repository (keyword search) | `member-aggregate/cmd/member-aggregate/main.go:L101-L127` |
| Data sources | Four catalogs: a data lake, the Core database, the memberships database and a member-aggregate database | `member-aggregate/cmd/member-aggregate/config/trino.go:L3-L17` |
| Base query | From a `members` table in the member-aggregate database, joined to `branches` and `user_consents`. Only members whose home location is the requested one **and who are active** | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L167-L197`, `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L1414-L1445` |
| What is returned per member | Name, phone, email, device identifier, the phone in international format, and three consent flags | `member-aggregate/cmd/member-aggregate/domain/user_response.go:L3-L7`, `member-aggregate/cmd/member-aggregate/domain/user_response.go:L21-L43` |
| Paging | Offset and limit, ordered by member identifier. Every page is a new query | `member-aggregate/cmd/member-aggregate/repository/user_repository.go:L88-L110` |
| Production limits | Two containers. The query engine is told not to retry, to stop a query after 30 seconds, and the client waits 60 seconds | `member-aggregate/.circleci/deployment-config/member-aggregate/platform.tfvars:L4-L9`, `member-aggregate/.circleci/deployment-config/member-aggregate/platform.tfvars:L51-L53` |

### D.3 Consent inside `member-aggregate`

This is a third place where consent values are held, next to the two stores described in [07](07-consent-management-deep-dive.md).

| Fact | Evidence |
|---|---|
| The three flags returned with a member come from the **marketing** purpose columns of a `user_consents` table for email, SMS and push | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L181-L185` |
| A caller may filter by one channel and purpose. It is optional | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L343-L377` |
| The "reachable" count shown with an audience total treats a missing consent row or an empty value as consent. Only a stored refusal counts as no consent | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L379-L396` |
| WhatsApp and phone-call consent are not in the returned flags | `member-aggregate/cmd/member-aggregate/domain/user_response.go:L3-L7` |

The flags are a copy for display and counting. They do not decide a send: `automations` and `communications` apply their own checks at send time, as described in [07](07-consent-management-deep-dive.md) and [23](23-automations-send-decisions.md). The "reachable" count can still differ from what is sent, because the count treats "no record" as consent and the send-time rules do not all do so.

### D.4 What remains unknown: freshness

The audience query runs against a copy of member data, not against the Core database that `communications` reads at send time. How that copy is filled is **not found in the analysed repositories**. The only hint is a hand-off note that names a data-replication product for a different table of the same database (`member-aggregate/docs/handoffs/CRMO-178.md:L9-L12`, Documentation). The delay between a change in the Core database (a member leaves, changes phone number, opts out) and its arrival in the copy is therefore unknown.

Two things limit the damage of a stale audience:

1. The recipient's consent and contact details are read again by `communications` at send time. The copy decides only who is considered.
2. The duplicate guards and limits in `automations` still apply.

What is not protected: a member who should newly be in the audience and is not yet in the copy is simply not contacted, and a member who became inactive but is still active in the copy is still considered.

## E. Observations

Facts with their evidence. Whether each is acceptable is a decision for the owners.

| # | Observation | Evidence |
|---|---|---|
| E1 | Registration succeeds when the consent sync to `communications` fails. The member record then holds a consent that the consent store does not | `users/cmd/users/internal/aggregation/service.go:L178-L186` |
| E2 | Event publishing after registration is not retried. A lost `NEW_MEMBER_ADDED` means no welcome email | `users/cmd/users/internal/notifications/service.go:L38-L54` |
| E3 | One device per member | `users/cmd/users/internal/device/service.go:L23-L30` |
| E4 | The password-reset link, with its token, and the sign-in code are inside command payloads on the commands topic, which production archives (see [24](24-messaging-infrastructure-and-alerting.md), section F) | `users/cmd/users/internal/notifications/internal/mapper/password_reset.go:L23-L27`, `auth-v2/cmd/auth-v2/usecase/mfa/mfa.go:L79-L97` |
| E5 | Sign-in and verification emails are fixed English text built outside the template system | Section C.2 |
| E6 | The `CONSENT_UPDATED` event from registration, and the consent flags from `member-aggregate`, cover email, SMS and push only | `users/cmd/users/internal/notifications/internal/mapper/consent.go:L12-L24`, `member-aggregate/cmd/member-aggregate/domain/user_response.go:L3-L7` |
| E7 | Audience pages are separate queries on changing data with offset paging. A member can be skipped or returned twice if the data changes between pages. `automations` holds the whole audience in memory and has duplicate guards (see [23](23-automations-send-decisions.md)) | `member-aggregate/cmd/member-aggregate/repository/user_repository.go:L98-L106` |
| E8 | An audience query that takes longer than 30 seconds is stopped and not retried by the query engine. For a campaign this surfaces as a failed fetch in `automations` | `member-aggregate/.circleci/deployment-config/member-aggregate/platform.tfvars:L51-L53` |
| E9 | The device handler logs the full registration event | `users/cmd/users/internal/device/internal/handler/handler.go:L29` |

E7 was read from the query construction and was not exercised.

## F. What was not read or not found

| Item | Status |
|---|---|
| The pipeline that fills the member-aggregate database and the data lake | NOT FOUND in the analysed repositories |
| The rest of the `users` service: profiles, leads, staff, cards, memberships, visits | Not read; outside messaging |
| The version 3 consent handler in `users` | Listed, not read line by line. The version 2 handler was read |
| `auth-v2` partner authorisations and settings | Not read; outside messaging |
| Individual audience filters and the tasks and tags endpoints of `member-aggregate` | Not read |
| `php-parity` | Not in the analysed repositories |
| Whether the `users` registration route serves production | Not determinable; see section B.2 |

## G. Key files

| # | File | Symbol | What to read it for |
|---|---|---|---|
| 1 | `users/cmd/users/internal/aggregation/service.go:L85-L210` | `Register` | Registration phases and what is not fatal |
| 2 | `users/cmd/users/internal/notifications/internal/publisher/publisher.go:L71-L94` | `PublishNewMemberAdded` | The event that starts welcome mail |
| 3 | `users/cmd/users/internal/passwordreset/service.go:L44-L96` | `Request` | Reset token and email request |
| 4 | `users/cmd/users/internal/device/internal/repository/repository.go:L40-L71` | `SaveDevice` | One device, newest wins |
| 5 | `auth-v2/cmd/auth-v2/usecase/mfa/email_service.go:L30-L48` | `Send` | The priority attribute |
| 6 | `member-aggregate/cmd/member-aggregate/usecase/users_finder.go:L45-L75` | `FetchUsers` | Audience to query |
| 7 | `member-aggregate/cmd/member-aggregate/repository/trino_query_builder.go:L167-L230` | `audienceUsersBaseBuilder` | Base query and consent columns |
