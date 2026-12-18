# 25 — Gateway routing and exposure

*Added on 18 December 2026 from three repositories that were not part of the first analysis: `gf-routing-infra` (route tables), `gf-v3-infra` (the public HTTP gateway) and `gf-app-infra` (the front door).*

Confidence for this document: CONFIRMED for what the Terraform files define. Nothing was called or probed; this is a reading of definitions, not a test of what is reachable. Evidence type is "Infrastructure definition" throughout.

## A. What this document settles

Gap §7 in [17](17-unknowns-and-gaps.md) asked which service receives a path that two services implement, and what is reachable from the internet. The route tables answer most of it.

1. **There are two gateway layers behind one front door.** A public HTTP gateway forwards whole path prefixes to newer services. Three routing gateways forward the older API paths one by one.
2. **Neither layer signs a user in.** The public HTTP gateway has no authorizer. The routing gateways only check that the request came through the front door. Every authentication rule described in [14](14-security-and-compliance.md) is enforced by the services themselves.
3. **`communications` is public under `/communications/v1/` and `/communications/v2/`.** Its internal prefix has no route in either layer.
4. **In production, message-template, consent, register and group-push paths still go to the Core API**, not to the newer implementations. Announcements go to `communications`.
5. **Horus message routes are routed in production**, including the route that reports a failed message.

## B. The path from a client to a service

```mermaid
flowchart LR
    C["Browser, mobile app,<br/>provider webhook"] --> FD["Front door<br/>web ACL attached"]
    FD -->|"communications/*, audiences-api/*,<br/>member-aggregate-api/*, auth-v2-api/*"| PUB["Public HTTP gateway<br/>no authorizer"]
    FD -->|"default, 2.*, 3.*, v3.*<br/>adds an origin header"| RGW["Routing gateways v1, v2, v3<br/>origin check only"]
    PUB --> VL1["Private link"]
    RGW --> VL2["Private link"]
    VL1 --> SVC["Services found through<br/>private service discovery"]
    VL2 --> SVC
    C -.->|"own public host name"| PUB
```

| Step | Fact | Evidence |
|---|---|---|
| Front door | One distribution with a web ACL attached | `gf-app-infra/modules/frontend-s3/main.tf:L60-L67`, `gf-app-infra/configs/platform.tfvars:L17` |
| Front door to routing gateways | Three origins, one per gateway. Each request gets the header `X-Origin-Verify` with a shared secret | `gf-app-infra/modules/frontend-s3/main.tf:L198-L253` |
| Default path, `2.*`, `3.*` and `v3.*` | Sent to the v1, v2 and v3 routing gateways | `gf-app-infra/modules/frontend-s3/main.tf:L276`, `gf-app-infra/modules/frontend-s3/main.tf:L1254-L1255`, `gf-app-infra/modules/frontend-s3/main.tf:L1281-L1282`, `gf-app-infra/modules/frontend-s3/main.tf:L1308-L1309` |
| The routing gateways are the default | A switch, true by default and not overridden in any environment file | `gf-app-infra/variables.tf:L1881-L1885`, `gf-app-infra/modules/frontend-s3/main.tf:L31-L33` |
| Front door to public HTTP gateway | One origin, no added header | `gf-app-infra/modules/frontend-s3/main.tf:L184-L196` |
| `communications/*` | Sent to the public HTTP gateway | `gf-app-infra/modules/frontend-s3/main.tf:L899-L920` |
| `audiences-api/*`, `communications-reports/*`, `member-aggregate-api/*`, `auth-v2-api/*` | Sent to the public HTTP gateway | `gf-app-infra/modules/frontend-s3/main.tf:L922-L928`, `gf-app-infra/modules/frontend-s3/main.tf:L948-L951`, `gf-app-infra/modules/frontend-s3/main.tf:L879-L882`, `gf-app-infra/modules/frontend-s3/main.tf:L1063-L1066` |
| Gateway to service | A private link to services registered in private service discovery | `gf-v3-infra/modules.tf:L53-L95`, `gf-routing-infra/modules.tf:L41-L47`, `gf-routing-infra/modules/http-apigw-routes/main.tf:L29-L49` |

## C. The public HTTP gateway

Defined in `gf-v3-infra`. Each service gets a fixed prefix, six HTTP methods and a catch-all path.

| Prefix | Service | Evidence |
|---|---|---|
| `/communications/v1/{proxy+}`, `/communications/v2/{proxy+}` | `communications` | `gf-v3-infra/modules/http-api-gateway/main.tf:L533-L572` |
| `/communications-reports/v1/{proxy+}` | `communications-reports` | `gf-v3-infra/modules/http-api-gateway/main.tf:L601-L626` |
| `/automations-api/v3/{proxy+}` | `automations` | `gf-v3-infra/modules/http-api-gateway/main.tf:L220-L244` |
| `/audiences-api/v1/{proxy+}` | `audiences` | `gf-v3-infra/modules/http-api-gateway/main.tf:L574-L599` |
| `/member-aggregate-api/{proxy+}` | `member-aggregate` | `gf-v3-infra/modules/http-api-gateway/main.tf:L506-L531` |
| `/auth-v2-api/{proxy+}` | `auth-v2` | `gf-v3-infra/modules/http-api-gateway/main.tf:L709-L734` |
| `/v3.0/members/{user_id}/push-notifications`, `/v3.0/push-notifications/{proxy+}` | `push-notifications` | `gf-v3-infra/modules/http-api-gateway/main.tf:L972-L1013` |
| `/task-management-api/v1/{proxy+}` (second pass, 18 Dec) | Task management. Not provided | `gf-v3-infra/modules/http-api-gateway/main.tf:L640-L653` |
| `/signup-api/v3/{proxy+}` (second pass, 18 Dec) | A sign-up service. Not provided | `gf-v3-infra/modules/http-api-gateway/main.tf:L205-L218` |
| `/external-crm-integrations/{proxy+}`, `/integrators-api/{proxy+}` (second pass, 18 Dec) | An external CRM integration service and an integrators API. Not provided | `gf-v3-infra/modules/http-api-gateway/main.tf:L682-L707`, `gf-v3-infra/modules/http-api-gateway/main.tf:L862-L867` |

| Property | Value | Evidence |
|---|---|---|
| Methods | GET, POST, PUT, DELETE, PATCH, HEAD | `gf-v3-infra/modules/http-api-gateway/variables.tf:L53-L57` |
| Authorizer | None. The word does not occur in the module except in two route names for partner authorisation | Search of `gf-v3-infra/modules/http-api-gateway/main.tf` |
| Throttling | A default for all routes: burst 1,000, rate 10,000. No per-route or per-tenant value | `gf-v3-infra/modules/http-api-gateway/main.tf:L72-L81` |
| Own host name | A public custom domain with its own DNS record | `gf-v3-infra/modules/http-api-gateway/main.tf:L48-L70` |
| Cross-origin rules | Any header and method, credentials allowed, for a list of the product's own origins | `gf-v3-infra/modules/http-api-gateway/main.tf:L21-L46` |

**What this means for `communications`.** Every route registered under `/communications/v1/` or `/communications/v2/` is reachable from the internet and protected only by the service's own middleware. That covers the staff APIs (token), the provider webhooks (signature) and the unsubscribe pages (signed link); the mechanism for each is listed in [14](14-security-and-compliance.md).

**What is not routed.** No route in `gf-v3-infra` or `gf-routing-infra` contains `communications-internal`, `internal-auth-v2-api`, `internal-member-aggregate-api`, `internal-audiences-api` or `status_range` (keyword search across both repositories; the only routes with "internal" in the path belong to bookings and subscriptions). By these definitions the internal prefixes, and the unauthenticated status route on `push-notifications` that gap §7 asked about, are reachable only from inside the private network.

## D. The routing gateways

Defined in `gf-routing-infra`. Three HTTP gateways named v1, v2 and v3 (`gf-routing-infra/modules.tf:L62-L99`). Routes are lists of path patterns with a default backend and optional per-method overrides (`gf-routing-infra/modules/http-apigw-routes/main.tf:L13-L96`). One table is used for production and one for every other environment.

### D.1 The origin check

| Fact | Evidence |
|---|---|
| Every route uses one custom authorizer | `gf-routing-infra/modules/http-apigw-routes/main.tf:L21-L27`, `gf-routing-infra/variables.tf:L41-L45` |
| The authorizer allows a request when the header `X-Origin-Verify` equals a stored token. It checks nothing else | `gf-routing-infra/modules/http-apigw-authorizer/lambda/origin-authorizer/index.js:L1-L41` |
| The result is cached for 300 seconds per header value | `gf-routing-infra/modules/http-apigw/main.tf:L98-L108` |
| On a cache miss it logs the request path, the caller address and the last four characters of the integrator token | `gf-routing-infra/modules/http-apigw-authorizer/lambda/origin-authorizer/index.js:L13-L27` |
| Throttling default: burst 1,000, rate 10,000 | `gf-routing-infra/modules/http-apigw/main.tf:L81-L84` |
| Access logs are kept 90 days | `gf-routing-infra/modules/http-apigw/main.tf:L94-L97` |

So the routing gateways prove that a request came through the front door. They do not identify a user or a location.

### D.2 Production routes for communication paths

From `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars`. "Core API" is the backend named `api-service`.

| Path | Goes to | Evidence |
|---|---|---|
| `/announcements/{proxy+}`, `/2.0/announcements/{proxy+}`, `/2.2/branches/{branch}/announcements` and below | `communications` | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L249-L252`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L731-L734`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L968-L975` |
| `/messages`, `/messages/{proxy+}`, `/2.0/messages/{proxy+}` (message templates) | Core API | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L253-L260`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L739-L742` |
| `/PushNotifications` and below | Core API; `POST /PushNotifications/sendToDevices` goes to a backend named `php-parity` | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L261-L278` |
| `/2.3/branches/{branch}/push-notifications/{proxy+}` | Core API | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1071-L1072` |
| `/v3.0/push-notifications/devices`, `/v3.0/members/{userID}/push-notifications` | `push-notifications` | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1397-L1404` |
| `/2.2/members/{member}/consent` | Core API | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L976-L979` |
| `/2.2/webhooks/{proxy+}` | Core API | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L980-L983` |
| `/2.0/register` | Core API | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L500-L503` |
| Horus: message reports, messages, message templates, message bundles, message credits, automated messages, `/v1/messages/failure`, and catch-alls for `/v1/` and `/v2/` | `horus` | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L345-L439` |
| `/v3.0/partner-authorizations` and `/exchange` | `auth-v2` | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1406-L1413` |
| The member's notification list: `/branch/{branch}/user/{user}/notifications/` and below, `/2.0/branches/{branch}/users/{user}/notifications` (second pass, 18 Dec) | Core API | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L279-L282`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L470-L473` |
| `/2.0/waivers`, `/2.2/electronic-agreements/` and below, the agreement paths of a member, `/2.3/branches/{branch}/agreements-template/` and below (second pass, 18 Dec) | Core API. The second of these includes the public redirect that a signature email links to | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L775-L798` |
| `/agreements/` and below, `/v3.0/document-templates` and below (second pass, 18 Dec) | A backend named `agreements` | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L295-L300`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1433-L1438` |
| Leads and interactions, versions 2.1 and 2.3 (second pass, 18 Dec) | Core API, except a location's marketing sources, which go to a backend named `tags` | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L811-L833`, `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1075-L1081` |
| A GoHighLevel sign-in callback, a webhook path and three settings paths under `/v3.0/integrations/ghl` (second pass, 18 Dec) | A backend named `integrations-ghl`. Not provided | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L1355-L1374` |

Production has 329 route patterns and the other table has 364 (counted by script). The rows marked "second pass" were added after a check of in-app, chat, voice, video and form-related communication; the flows are in [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md).

### D.3 Where the test table differs

| Path | Production | Other environments | Evidence |
|---|---|---|---|
| `/2.3/branches/{branch}/push-notifications/group-messages` | Falls under the Core API pattern above | `push-notifications` | `gf-routing-infra/configs/routes/apigw-routing-non-plat.tfvars:L1425-L1426` |
| `/2.0/announcements` (no trailing path) | No such route | `communications` | `gf-routing-infra/configs/routes/apigw-routing-non-plat.tfvars:L876-L877` |
| `/2.1/branches/{branch}/users/{user}/notifications` | No such route | `php-parity` | `gf-routing-infra/configs/routes/apigw-routing-non-plat.tfvars:L1005-L1006` |
| `/2.0/register` | Core API | `php-parity` | `gf-routing-infra/configs/routes/apigw-routing-non-plat.tfvars:L596-L599` |

`php-parity` is registered as a private service (`gf-app-infra/variables.tf:L1325`). Its source is **not in the analysed repositories**, so what it does with these paths is unknown.

## E. Answers to the questions in gap §7

| Question | Answer from the route tables | Confidence |
|---|---|---|
| Message-template routes exist in the Core API and in `communications`. Which gets production traffic? | The Core API. The only paths routed to `communications` by the routing gateways are announcements | CONFIRMED for routing; traffic volumes are not in code |
| Group push exists in the Core API and in `push-notifications`. Which gets production traffic? | The Core API in production. The newer service has the route only in the other environments | CONFIRMED for routing |
| Are the Horus SMS endpoints still routed? | Yes, all of them, in production | CONFIRMED for routing. See [26](26-notifier-pusher-and-horus-sms.md) for what happens behind them |
| Is the unauthenticated status route on `push-notifications` exposed? | No route for it in either layer | CONFIRMED for these two repositories |
| Which endpoint does the dashboard call for a manual SMS? | Not answerable here. Both the Horus route and `/communications/v1/sms/send` are routed. The front-end code is still not available | NOT FOUND |

## F. Observations

Facts with their evidence. No request was sent to check any of them.

| # | Observation | Evidence |
|---|---|---|
| F1 | The public HTTP gateway has no authorizer and its own public host name, and the front door adds no origin header for it. By definition a caller can reach `/communications/…` on that host without passing the front door or its web ACL | `gf-v3-infra/modules/http-api-gateway/main.tf:L48-L70`, `gf-app-infra/modules/frontend-s3/main.tf:L184-L196` |
| F2 | Throttling is one default per gateway stage. Nothing at the gateway limits one tenant or one route, so [14](14-security-and-compliance.md)'s note that no rate limiting was found in the services is not compensated here | `gf-v3-infra/modules/http-api-gateway/main.tf:L77-L80`, `gf-routing-infra/modules/http-apigw/main.tf:L81-L84` |
| F3 | The Horus route that marks a message as failed and refunds its credits is published on the routing gateway. It is protected by an API key inside Horus | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L406-L409`, `horus/app/src/messages/routes/apiKeyAuthenticated/v1/messages.ts:L13-L21` |
| F4 | `member-aggregate`, which returns names, phone numbers and email addresses of a location's members, has a public prefix. Its public routes are wrapped in a location check and a permission check for the audiences resource, with administrator roles as the fallback | `gf-v3-infra/modules/http-api-gateway/main.tf:L506-L531`, `member-aggregate/cmd/member-aggregate/api/users.go:L64-L96` |
| F5 | The origin authorizer writes the last four characters of integrator tokens to its log | `gf-routing-infra/modules/http-apigw-authorizer/lambda/origin-authorizer/index.js:L24-L25` |
| F6 | The same path can be served by different services in production and in test, so a test result does not always describe production behaviour | Section D.3 |

## G. Ownership of routing

`gf-routing-infra` is owned by `@glofoxinc/SRE` (`gf-routing-infra/CODEOWNERS:L1-L2`). Its README says route rules are written by the domain teams and applied by that team, and names three domains as examples, one of them "Connect" (`gf-routing-infra/README.md:L24-L25`, Documentation). `@glofoxinc/connect` is the handle that owns `communications`. No `CODEOWNERS` file was found in `gf-v3-infra` or `gf-app-infra`.

## H. What was not read or not found

| Item | Status |
|---|---|
| Dashboard, member app and Desk front-end code | NOT FOUND in the analysed repositories. Which API a client calls is still unknown |
| The `php-parity` service | Not in the analysed repositories |
| The web ACL rules | Only its identifier is referenced; the rules are not in these repositories |
| The private gateway and the integrator gateway in `gf-v3-infra` | Only their health routes are defined there; not relevant to messaging |
| Load-balancer listeners in `gf-app-infra` | Listed only. None is defined for `communications` or `push-notifications`; Horus has one |
| Route tables outside the communication paths | Not read |

## I. Key files

| # | File | What to read it for |
|---|---|---|
| 1 | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L248-L282` | Production routes for communications paths |
| 2 | `gf-routing-infra/configs/routes/apigw-routing-plat.tfvars:L345-L439` | Production routes to Horus |
| 3 | `gf-routing-infra/modules/http-apigw-authorizer/lambda/origin-authorizer/index.js:L1-L68` | The origin check |
| 4 | `gf-v3-infra/modules/http-api-gateway/main.tf:L533-L626` | Public prefixes for `communications`, `audiences` and reports |
| 5 | `gf-app-infra/modules/frontend-s3/main.tf:L184-L253` | Front-door origins |
