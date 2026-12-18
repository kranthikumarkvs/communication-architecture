# Glofox communication architecture — documentation package

Code-first reverse engineering of how Glofox sends and receives SMS, email, push notifications and WhatsApp messages, how it manages consent and preferences, and what the code holds for in-app, chat, voice, video and form-related communication. Written for engineers, architects and product stakeholders who have never worked on Glofox.

| | |
|---|---|
| Method | Read-only static analysis. No services, tests or scripts from the repositories were executed. No provider APIs were called. |
| Repositories analysed | `api`, `automations`, `communications`, `gopkg`, `horus`, `users`, `auth-v2`, `member-aggregate`, `glofox` (for `notifier-pusher` and the login service), `gf-app-infra`, `gf-cloudwatch-alarms`, `gf-routing-infra`, `gf-v3-infra`, and the WhatsApp path of `gymsales`, which belongs to another product and sits in a separate folder |
| Context used | Meeting transcript of 16 December 2026 (IPS platform alignment) and the IPS Communication Requirements Template. Both are context, not proof. |
| Status | A reading of code, waiting for validation by the teams that own it. Deep for `communications`, partial for every other repository; see [Coverage by code area](#coverage-by-code-area). Of the 27 gaps in [30-unknowns-and-gaps.md](30-unknowns-and-gaps.md), 4 are closed, 11 are narrowed and 12 are open. |

## Start here

| If you want to… | Read |
|---|---|
| Get the picture in five minutes | [00-executive-summary.md](00-executive-summary.md) |
| Present the architecture to another team | [31-developer-knowledge-transfer-guide.md](31-developer-knowledge-transfer-guide.md) |
| See how one channel or area works: its architecture, workflow and sequence diagrams | The deep dive for it, [03](03-sms-deep-dive.md) to [13](13-forms-deep-dive.md) |
| Fill in the IPS requirements template for Glofox | [33-ips-template-prefill-glofox.md](33-ips-template-prefill-glofox.md) |
| Know what could not be verified | [30-unknowns-and-gaps.md](30-unknowns-and-gaps.md) |
| Check a claim against source | [32-evidence-index.md](32-evidence-index.md) |
| Know what a queue does with a failing command, and what has an alarm | [23-messaging-infrastructure-and-alerting.md](23-messaging-infrastructure-and-alerting.md) |
| Know which service answers a path in production | [24-gateway-routing-and-exposure.md](24-gateway-routing-and-exposure.md) |

## Contents

| # | Document | What it covers |
|---|---|---|
| | **Orientation** | |
| 00 | [Executive summary](00-executive-summary.md) | Capabilities, key findings, transcript-versus-code comparison |
| 01 | [Repository inventory](01-repository-inventory.md) | Each repository: purpose, stack, entry points, workers, storage |
| 02 | [Overall architecture](02-overall-architecture.md) | The common send pattern and how channels relate |
| | **Deep dives, one for each channel and area** | |
| 03 | [SMS deep dive](03-sms-deep-dive.md) | Sending, credits, inbound, delivery receipts, sender registration |
| 04 | [Email deep dive](04-email-deep-dive.md) | Sending, sub-users, unsubscribe, delivery events, insights |
| 05 | [Push notifications deep dive](05-push-notifications-deep-dive.md) | Device registration, FCM and APNs delivery, legacy endpoints |
| 06 | [WhatsApp deep dive](06-whatsapp-deep-dive.md) | GymSales bridge, templates, allowances and usage |
| 07 | [Consent management deep dive](07-consent-management-deep-dive.md) | Schemas, storage, send-time checks, history |
| 08 | [Communication templates deep dive](08-communication-templates-deep-dive.md) | Where message content and templates live |
| 09 | [In-app deep dive](09-in-app-deep-dive.md) | The member's notification feed in its two implementations, announcements, the staff conversation view, staff tasks that an automation creates |
| 10 | [Chat deep dive](10-chat-deep-dive.md) | Conversations over SMS and WhatsApp as the nearest thing to chat, the support tools that receive staff records, words that look like chat and are not |
| 11 | [Voice deep dive](11-voice-deep-dive.md) | Call logging on a lead, call tasks for staff, phone call as a consent channel |
| 12 | [Video deep dive](12-video-deep-dive.md) | Online classes: the join link a member receives, how it is built and where it travels, the services around it; video on an announcement |
| 13 | [Forms deep dive](13-forms-deep-dive.md) | Electronic agreements, waivers and terms, registration and a location's own questions, leads and their sources, the bot check, cancellation requests, services seen by name only |
| | **Rules around a send** | |
| 14 | [Communication preferences](14-communication-preferences.md) | Opt-in and opt-out paths, unsubscribe, keyword handling |
| 15 | [Announcements and supporting capabilities](15-announcements-and-supporting-capabilities.md) | In-app announcements, moderation, attachments, conversations |
| 16 | [Automations: how sends are decided](16-automations-send-decisions.md) | What starts a send, recipient lists, recipient limits, duplicate guards and quiet hours in `automations` |
| | **Services around the edge** | |
| 17 | [notifier-pusher and the Horus SMS path](17-notifier-pusher-and-horus-sms.md) | The older SMS path end to end, partner webhooks, the mailing-list link, the GymSales member sync |
| 18 | [Users, authentication and audience services](18-users-auth-and-audience-services.md) | Device storage, registration, password reset, sign-in codes on the priority queue, how an audience becomes a recipient list |
| 19 | [GymSales side of WhatsApp](19-gymsales-side-of-whatsapp.md) | What happens to a WhatsApp message after Glofox hands it over: provider, session rule, consent notice, templates, statuses, storage |
| | **Platform** | |
| 20 | [Provider integrations](20-provider-integrations.md) | Twilio, SendGrid, FCM, APNs, GymSales, BeeFree, Azure OpenAI, and the vendors behind documents to sign and support tools |
| 21 | [Tenant configuration](21-tenant-configuration.md) | Multi-tenancy rules and the configuration inventory |
| 22 | [Data storage and models](22-data-storage-and-models.md) | Databases, collections, tables, entity relationships |
| 23 | [Messaging infrastructure and alerting](23-messaging-infrastructure-and-alerting.md) | Queues, topics, receive limits, dead-letter queues, the topic archive, databases and buckets, alarms |
| 24 | [Gateway routing and exposure](24-gateway-routing-and-exposure.md) | The two gateway layers, what they check, and which implementation each path reaches in production |
| 25 | [Reliability and error handling](25-reliability-and-error-handling.md) | Retries, duplicates, loss, failure paths |
| 26 | [Observability and operations](26-observability-and-operations.md) | Logs, traces, alerts, identifiers, troubleshooting guide |
| 27 | [Security and compliance](27-security-and-compliance.md) | Authentication, webhook verification, PII handling, controls |
| 28 | [Cross-repository dependencies](28-cross-repository-dependencies.md) | Topics, queues, events, HTTP calls, shared databases |
| | **Reference** | |
| 29 | [Architecture diagrams](29-architecture-diagrams.md) | The cross-capability diagrams in one place |
| 30 | [Unknowns and gaps](30-unknowns-and-gaps.md) | Missing repositories, unverified behaviour, questions to ask |
| 31 | [Developer knowledge-transfer guide](31-developer-knowledge-transfer-guide.md) | Walkthrough, glossary, FAQ, 30-minute agenda |
| 32 | [Evidence index](32-evidence-index.md) | Central list of findings with source references |
| 33 | [IPS template pre-fill for Glofox](33-ips-template-prefill-glofox.md) | Findings mapped onto Part A, B and C of the IPS template |

Each deep dive has the same sections: a functional overview, the architecture and the workflow, sequence diagrams, an implementation walkthrough and the limitations visible in code.

## Recommended reading order

1. 00 Executive summary
2. 02 Overall architecture
3. The deep dive for the channel or area you care about, 03 to 13
4. 14 to 16 for preferences, supporting capabilities and what `automations` decides before a send
5. 17 to 19 for the services around the edge
6. 20 to 24 for providers, tenant configuration, data, infrastructure and gateways
7. 25 to 28 for reliability, operations, security and dependencies
8. 30 Unknowns and gaps

## How evidence is written

Every technical statement points at source. References use one format throughout so they can be checked mechanically:

```
`<repository>/<path-inside-repository>:L<start>-L<end>`
```

Example: `communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198` means lines 110 to 198 of that file in the `communications` repository. All paths are relative to the `glofoxinc/` folder that holds the thirteen Glofox repositories. A path that starts with `gymsales/` is relative to the separate folder that holds the `gymsales` clone.

Line numbers are valid for these commits only. Eight of the repositories (`users`, `auth-v2`, `member-aggregate`, `glofox` and the four that start with `gf-`) are shallow clones, so only that one commit was available:

| Repository | Branch | Commit |
|---|---|---|
| `api` | `master` | `17271b93c08663f273488881cab3ed183859233a` |
| `automations` | `master` | `d84292614ecc45d1ad59b3767e2aff08e0223c28` |
| `communications` | `main` | `a1e8e008652c22b6a1072ec1404465220da827af` |
| `gopkg` | `master` | `c41bf72bf9e34d539466a0b9e4731ac493eae093` |
| `horus` | `master` | `77cfe73265e0d616efecc8a3dace7aa559c635bc` |
| `users` | `main` | `d61fdd71af8db174179f1304fb2b3ea8c9369b04` |
| `auth-v2` | `main` | `f64981864a31b60cd545ced1859d99910d651605` |
| `member-aggregate` | `main` | `eb9f82e07dc30e1ca8ac83bd10994860355a3491` |
| `glofox` | `master` | `7a2ad6b3b0739c73f9b6534c7dbaec9377ae3474` |
| `gf-app-infra` | `master` | `a8a1fc91a5d97ffd2256d480b26eff3d45d0dd76` |
| `gf-cloudwatch-alarms` | `master` | `0e7df99fa2a22b9f17573fe8717d2724d6a5ebb3` |
| `gf-routing-infra` | `main` | `460e3115eb7ac30278ece94628d04e986dc1b83d` |
| `gf-v3-infra` | `master` | `c5c279963e85f264ba6d055e685fa1c724b4af40` |
| `gymsales` (separate folder) | `master` | `4b803c5c5a044fe373417628a624ea68cfabcaab` |

Part of the reading, and all of the final checks, were made on clones of the thirteen Glofox repositories in an analysis workspace, at the same commits. Where a default branch had moved on, the pinned commit was fetched and checked out there. The repositories as provided were not changed.

### Confidence labels

| Label | Meaning |
|---|---|
| **CONFIRMED** | Directly supported by implementation that was read. |
| **PARTIALLY VERIFIED** | Some implementation is visible, but the full workflow cannot be established from these repositories. |
| **CONTEXT ONLY** | Mentioned in the transcript or in repository documentation, not confirmed in implementation. |
| **NOT FOUND** | Not identified in the analysed repositories. This is not proof that the capability does not exist elsewhere. |

### Evidence types

Direct code implementation, Configuration, Automated test, Infrastructure definition, Documentation, Meeting transcript.

One statement in the package rests on an outside source and says so where it appears: the end date that Twilio has announced for its Notify product, in [17](17-notifier-pusher-and-horus-sms.md), section D.3. It is not repository evidence.

## Ground rules that were followed

- No application source code was modified. The only files written are in this `docs/communication-architecture/glofox/` folder, which sits outside every repository that was analysed.
- The `gymsales` repository and the `notifier-pusher` package contain environment and key files. None was opened.
- No customer brand is named. Two runtimes of `notifier-pusher` that each serve one customer brand are called "brand runtimes" and were not read. A list of public routes in the Core API holds two route names taken from a customer's name; the file is cited by line range and the names are not reproduced.
- No secret values, API keys, tokens, provider account identifiers, customer mailbox addresses or personal names appear in these documents. Where source contains such values, the document points at the file and line without reproducing the value.
- Vendored code under `communications/vendor/` was read only for the shared messaging contract (`message-libs-go`), because it defines queue names, topic names and event schemas that cross repository boundaries.
- Each repository ships a `semantic-index/` folder written by earlier tooling. It was used for orientation only. Its line numbers had drifted, so every reference here was re-read from the current files.

## Verification performed

The checks below were run on all 35 files of the package, in an analysis workspace that holds clones of the thirteen Glofox repositories at the pinned commits. The `gymsales` clone is not in that workspace. Its references were checked where that clone is kept, and its commit was read again at the end and is unchanged.

| Check | Method | Result |
|---|---|---|
| Every analysed repository inventoried | The thirteen Glofox repositories and the `gymsales` path compared with [01](01-repository-inventory.md) | 14 of 14 |
| Source references exist | A read-only script resolved every reference and every evidence-index record. A path must exist with the same letter case, and the file must have at least as many lines as the reference cites | 3,057 references to 643 files, and 45 mentions of a folder. 0 failures among the 2,880 references and 613 files in the thirteen Glofox repositories. The other 177 references, to 30 files in `gymsales`, were checked against that clone |
| Source references say what is claimed, evidence index | For each of the 186 code records, the symbol named in the record was searched in the cited lines | 156 records name a symbol. 139 matched in the cited lines. 16 cite a few lines inside the named function, whose declaration is up to 60 lines earlier. 1 names a family of settings and was confirmed by count. The other 30 records name no symbol (route entries, deployment settings) |
| Source references say what is claimed, in the documents | 891 distinct references were compared with the sentence they support: an identifier from the sentence was searched in the cited lines, and where that did not settle it the cited lines were printed and read beside the sentence | 212 matched automatically. 679 were printed and read. The remaining references rest on the existence check in the row above and on the evidence index |
| Line numbers still valid | Commit of each repository read again at the end, in the workspace clones and in the repositories as provided | Unchanged from the table above, for all fourteen |
| Mermaid syntax | Every diagram block parsed with Mermaid 10 | 63 of 63 |
| Markdown links | Every relative link resolved to a file in this folder | 1,095 links, with their section anchors. 0 broken |
| Section pointers | Every pointer of the form "document, section" into a deep dive, and every pointer inside the deep dives 09 to 13, resolved to a heading or a table row | 307 pointers. 0 unresolved |
| Table shape | Every table row compared with its header for the number of cells | 564 tables. 0 rows with a different number of cells |
| Sensitive content | Pattern scan for provider identifiers, keys, tokens, email addresses, account numbers, addresses of services and webhooks, customer brand names and meeting participants' names | 0 hits. The only long hexadecimal strings are the fourteen commit hashes, and the only web address is the outside source named under Evidence types. Participants' names were taken from the transcript's speaker labels and brand names from runtime and route names; none appears in the package |
| No source changed | `git status` read without taking locks, in all fourteen repositories as provided and, at the end, in the thirteen workspace clones | No modified, added or deleted file in any of them. The commits of the repositories as provided are unchanged |
| Statements of absence | Fourteen capability topics that the package reports as "not found" were searched by keyword across `api`, `automations`, `communications`, `gopkg` and `horus`. Statements of absence about the other repositories rest on keyword searches, each named beside the statement or in that document's section on what was not read or not found. The searches for in-app, chat, voice, video and forms were run as one script across the thirteen Glofox repositories; the words and the hits are in section H of each of [09](09-in-app-deep-dive.md) to [13](13-forms-deep-dive.md) | 14 topics, 24 further searches and 22 searches for the five areas are recorded |

What was executed, and why: no application code, test, build or service from the repositories was run. The work used read-only shell commands (list, search, print lines) and, for the checks above, a few short scripts written for this analysis and kept outside the repositories and outside this folder. They were needed because the brief requires that file paths and line references be checked against the actual source files. The only git commands used on the repositories as provided were read-only: `ls-files` to confirm the letter case of a path, `rev-parse` to read the commits, `log` to read a commit date, and `status` with optional locks switched off. The clones in the analysis workspace were made for reading only. One web search was made, for the end date of Twilio Notify; no provider interface was called.

What these checks do not prove: that a statement's interpretation of the code is right. That rests on reading, and on the review of the owning team. An automatic match shows that the cited lines mention something the sentence names, not that the sentence is true.

### Completeness against the brief

| Item | Status |
|---|---|
| Each discovered capability documented | SMS, email, push, WhatsApp, consent, templates, in-app, chat, voice, video and forms in the deep dives [03](03-sms-deep-dive.md) to [13](13-forms-deep-dive.md); preferences, supporting capabilities and the automation rules in [14](14-communication-preferences.md) to [16](16-automations-send-decisions.md); the services around the edge in [17](17-notifier-pusher-and-horus-sms.md) to [19](19-gymsales-side-of-whatsapp.md); infrastructure and gateways in [23](23-messaging-infrastructure-and-alerting.md) and [24](24-gateway-routing-and-exposure.md). Not every capability in the analysed repositories has been discovered; see Coverage by code area |
| Major workflows have traceable entry points | Yes; each deep dive has a reading-order table that starts at the entry point |
| Provider integrations have code references | Yes; [20](20-provider-integrations.md) |
| Tenant configuration investigated | Yes; [21](21-tenant-configuration.md) |
| Consent interactions investigated | Yes; [07](07-consent-management-deep-dive.md), [14](14-communication-preferences.md) |
| Storage dependencies investigated | Yes; [22](22-data-storage-and-models.md) |
| Failure handling investigated | Yes; [25](25-reliability-and-error-handling.md), [23](23-messaging-infrastructure-and-alerting.md) |
| Operational tooling investigated | Yes; [26](26-observability-and-operations.md), [23](23-messaging-infrastructure-and-alerting.md) |
| Diagrams reflect verified findings | Each diagram sits beside, or links to, the evidence for its elements |
| Unknowns documented | 27 gaps in [30](30-unknowns-and-gaps.md): 4 closed, 11 narrowed, 12 open |
| Sections incomplete for lack of evidence | Listed at the end of [30](30-unknowns-and-gaps.md) |

Coverage is **not** complete, even inside the analysed repositories. It is deep for `communications` and partial for everything else. The Core API, `automations`, Horus and `gopkg` were read where a traced send path touched them. `users`, `auth-v2`, `member-aggregate`, `glofox` and the four infrastructure repositories were read only where they touch member communication, and `gymsales` only for the WhatsApp path. It is also not complete for Glofox communications as a whole: the front ends, several services, the shared infrastructure modules and the MongoDB cluster definitions were not part of the analysis.

## Coverage by code area

Counts of source files, excluding tests, mocks and vendored code. "Cited" is the number of files this package references. It understates what was read in `communications` and is a fair guide elsewhere: an area with few cited files was not read systematically, and a "not found" about it rests on keyword search only.

| Area | Files | Cited |
|---|---|---|
| `communications/cmd/communications/` | 371 | 138 |
| `communications/cmd/push-notifications/` | 40 | 19 |
| `communications/cmd/communications-reports/` | 26 | 6 |
| `communications/pkg/` | 106 | 10 |
| `automations/executors/` | 131 | 29 |
| `automations/triggers/` | 126 | 11 |
| `automations/infrastructure/` | 146 | 16 |
| `automations/interfaces/` | 86 | 14 |
| `automations/workflows/` | 177 | 4 |
| `automations/common/` | 131 | 3 |
| `api/app/Glofox/Domain/Communications/` | 14 | 3 |
| `api/app/Glofox/Domain/Transactional/` | 125 | 26 |
| `api/app/Glofox/Domain/Notifications/` | 33 | 7 |
| `api/app/Glofox/Domain/Webhooks/` | 5 | 5 |
| `api/app/Glofox/Domain/Integrations/` | 46 | 2 |
| `api/app/Glofox/Domain/Interactions/` | 29 | 6 |
| `api/app/Glofox/Domain/Leads/` | 81 | 9 |
| `horus/app/src/messages/` | 56 | 16 |
| `gopkg/cmd/desk/` | 241 | 12 |
| `gopkg/pkg/clients/sms/` | 24 | 7 |
| `gopkg/cmd/electronic-agreements/` | 136 | 6 |
| `api/app/Glofox/Domain/ElectronicAgreements/` | 52 | 7 |
| `api/app/Glofox/Domain/Events/` (classes) | 88 | 4 |
| `api/app/Glofox/Domain/Terms/` | 8 | 1 |
| `api/app/Glofox/Domain/Recaptcha/` | 4 | 1 |
| `gopkg/cmd/live-stream-installer/` | 8 | 2 |
| `gopkg/cmd/webhooks/` | 4 | 1 |
| `users/cmd/users/` | 197 | 22 |
| `users/pkg/` | 90 | 0 |
| `auth-v2/cmd/auth-v2/` | 35 | 6 |
| `member-aggregate/cmd/member-aggregate/` | 26 | 7 |
| `member-aggregate/cmd/audiences/` | 27 | 3 |
| `glofox/packages/notifier-pusher/src/` | 260 | 31 |
| `glofox/packages/auth/src/` | 139 | 4 |
| `gf-app-infra/` (definition, variable and template files) | 75 | 11 |
| `gf-cloudwatch-alarms/` | 23 | 7 |
| `gf-routing-infra/` | 31 | 10 |
| `gf-v3-infra/` | 32 | 3 |
| `gymsales/app/` (Ruby files; another product) | 1,283 | 28 |

How to read the table. The infrastructure repositories have few files, and each of the large ones was searched in full for the queue, topic, alarm and route names in this package, so their low counts understate the coverage. The application repositories are the opposite: `users`, `notifier-pusher`, the login package and above all `gymsales` were read along one path each, and a "not found" about the rest of them rests on keyword search only.

The Core API `Interactions` and `Leads` folders, its agreements folder, and the agreements service in `gopkg` were read along the paths that reach a member, not as a whole. The areas that are thin are the next places to read: the rest of those four, the rest of the Core API `Transactional`, `Notifications` and `Integrations` folders, the `automations` workflow and target-finder code, the shared packages of `users`, and the runtimes of `notifier-pusher` that were not opened.

## Known limits of this package

- Queue, topic, alarm and gateway definitions were read. Outside the analysed repositories: the shared Terraform modules they call (topic access policies, the archive subscription, alarm evaluation periods) and the definitions of the MongoDB clusters.
- Runtime data was not inspected. Statements about what is stored describe the code that writes it, not the contents of any database. The same holds for feature-flag values and for the state of any switch.
- Volumes, costs, customer adoption and incident history cannot be derived from source. The IPS template rows that need them are marked unknown. This includes how much traffic each of the two SMS paths carries.
- A route in a route table, a container count in a deployment file and an alarm definition show what is configured. They do not show what is running or used.
- `gymsales` belongs to another product. Only the path that a Glofox WhatsApp message takes through it was read.
- Eight of the repositories are shallow clones at one commit each. History, branches and open changes were not looked at.
- No front end was analysed. Every statement about a form, a chat view or an in-app screen describes what a server accepts or returns, not what a person sees.
- Eight services or pages that carry part of the in-app, video and form flows are known by name only: the live class link service, task management, a sign-up service, a GoHighLevel integration, an external CRM integration, an integrators API, a backend named `tags` and the agreement viewer.
- `gymsales` was not searched for in-app, chat, voice, video or form features. Whether that product has them is outside this package.
