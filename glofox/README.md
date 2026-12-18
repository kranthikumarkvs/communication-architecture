# Glofox communication architecture — documentation package

Code-first reverse engineering of how Glofox sends and receives SMS, email, push notifications and WhatsApp messages, and how it manages consent and preferences. Since a second pass on 18 December 2026 it also covers what the code holds for in-app, chat, voice, video and form-related communication, with a deep dive for each. Written for engineers, architects and product stakeholders who have never worked on Glofox.

| | |
|---|---|
| Prepared | 17 December 2026. Extended on 18 December 2026, and again that day in a second pass |
| Method | Read-only static analysis. No services, tests or scripts from the repositories were executed. No provider APIs were called. |
| Repositories analysed | First version: `api`, `automations`, `communications`, `gopkg`, `horus`. Added on 18 December 2026: `users`, `auth-v2`, `member-aggregate`, `glofox` (for `notifier-pusher` and the login service), `gf-app-infra`, `gf-cloudwatch-alarms`, `gf-routing-infra`, `gf-v3-infra`, and the WhatsApp path of `gymsales`, which belongs to another product and sits in a separate folder |
| Context used | Meeting transcript of 16 December 2026 (IPS platform alignment) and the IPS Communication Requirements Template. Both are context, not proof. |
| Status | Corrected on 17 December 2026 and extended twice on 18 December 2026; see [Corrections](#corrections), [What the 18 December extension changed](#what-the-18-december-extension-changed) and [What the second pass of 18 December changed](#what-the-second-pass-of-18-december-changed). Deep for `communications`, partial for every other repository; see [Coverage by code area](#coverage-by-code-area). Of the 27 gaps in [17-unknowns-and-gaps.md](17-unknowns-and-gaps.md), 4 are closed, 11 are narrowed and 12 are open. |

## Start here

| If you want to… | Read |
|---|---|
| Get the picture in five minutes | [00-executive-summary.md](00-executive-summary.md) |
| Present the architecture to another team | [18-developer-knowledge-transfer-guide.md](18-developer-knowledge-transfer-guide.md) |
| Fill in the IPS requirements template for Glofox | [21-ips-template-prefill-glofox.md](21-ips-template-prefill-glofox.md) |
| Know what could not be verified | [17-unknowns-and-gaps.md](17-unknowns-and-gaps.md) |
| Check a claim against source | [19-evidence-index.md](19-evidence-index.md) |
| Know what a queue does with a failing command, and what has an alarm | [24-messaging-infrastructure-and-alerting.md](24-messaging-infrastructure-and-alerting.md) |
| Know which service answers a path in production | [25-gateway-routing-and-exposure.md](25-gateway-routing-and-exposure.md) |
| See what changed on 18 December | [What the 18 December extension changed](#what-the-18-december-extension-changed), [What the second pass of 18 December changed](#what-the-second-pass-of-18-december-changed) |
| Know whether Glofox has in-app messages, chat, voice, video or forms | [29-in-app-deep-dive.md](29-in-app-deep-dive.md), [30-chat-deep-dive.md](30-chat-deep-dive.md), [31-voice-deep-dive.md](31-voice-deep-dive.md), [32-video-deep-dive.md](32-video-deep-dive.md), [33-forms-deep-dive.md](33-forms-deep-dive.md). The five are summarised in one table in [00-executive-summary.md](00-executive-summary.md) |

## Contents

| # | Document | What it covers |
|---|---|---|
| 00 | [Executive summary](00-executive-summary.md) | Capabilities, key findings, transcript-versus-code comparison |
| 01 | [Repository inventory](01-repository-inventory.md) | Each repository: purpose, stack, entry points, workers, storage |
| 02 | [Overall architecture](02-overall-architecture.md) | The common send pattern and how channels relate |
| 03 | [SMS deep dive](03-sms-deep-dive.md) | Sending, credits, inbound, delivery receipts, sender registration |
| 04 | [Email deep dive](04-email-deep-dive.md) | Sending, sub-users, unsubscribe, delivery events, insights |
| 05 | [Push notifications deep dive](05-push-notifications-deep-dive.md) | Device registration, FCM and APNs delivery, legacy endpoints |
| 06 | [WhatsApp deep dive](06-whatsapp-deep-dive.md) | GymSales bridge, templates, allowances and usage |
| 07 | [Consent management deep dive](07-consent-management-deep-dive.md) | Schemas, storage, send-time checks, history |
| 08 | [Communication preferences](08-communication-preferences.md) | Opt-in and opt-out paths, unsubscribe, keyword handling |
| 09 | [Provider integrations](09-provider-integrations.md) | Twilio, SendGrid, FCM, APNs, GymSales, BeeFree, Azure OpenAI |
| 10 | [Tenant configuration](10-tenant-configuration.md) | Multi-tenancy rules and the configuration inventory |
| 11 | [Data storage and models](11-data-storage-and-models.md) | Databases, collections, tables, entity relationships |
| 12 | [Reliability and error handling](12-reliability-and-error-handling.md) | Retries, duplicates, loss, failure paths |
| 13 | [Observability and operations](13-observability-and-operations.md) | Logs, traces, alerts, identifiers, troubleshooting guide |
| 14 | [Security and compliance](14-security-and-compliance.md) | Authentication, webhook verification, PII handling, controls |
| 15 | [Cross-repository dependencies](15-cross-repository-dependencies.md) | Topics, queues, events, HTTP calls, shared databases |
| 16 | [Architecture diagrams](16-architecture-diagrams.md) | The five cross-capability diagrams in one place, redrawn on 18 December 2026 |
| 17 | [Unknowns and gaps](17-unknowns-and-gaps.md) | Missing repositories, unverified behaviour, questions to ask |
| 18 | [Developer knowledge-transfer guide](18-developer-knowledge-transfer-guide.md) | Walkthrough, glossary, FAQ, 30-minute agenda |
| 19 | [Evidence index](19-evidence-index.md) | Central list of findings with source references |
| 20 | [Communication templates deep dive](20-communication-templates-deep-dive.md) | Additional capability: where message content and templates live |
| 21 | [IPS template pre-fill for Glofox](21-ips-template-prefill-glofox.md) | Findings mapped onto Part A, B and C of the IPS template |
| 22 | [Announcements and supporting capabilities](22-announcements-and-supporting-capabilities.md) | Additional capabilities: in-app announcements, moderation, attachments, conversations |
| 23 | [Automations: how sends are decided](23-automations-send-decisions.md) | What starts a send, recipient lists, recipient limits, duplicate guards and quiet hours in `automations` |
| 24 | [Messaging infrastructure and alerting](24-messaging-infrastructure-and-alerting.md) | Added 18 December. Queues, topics, receive limits, dead-letter queues, the topic archive, databases and buckets, alarms |
| 25 | [Gateway routing and exposure](25-gateway-routing-and-exposure.md) | Added 18 December. The two gateway layers, what they check, and which implementation each path reaches in production |
| 26 | [notifier-pusher and the Horus SMS path](26-notifier-pusher-and-horus-sms.md) | Added 18 December. The older SMS path end to end, partner webhooks, the mailing-list link, the GymSales member sync |
| 27 | [Users, auth and audience services](27-users-auth-and-audience-services.md) | Added 18 December. Device storage, registration, password reset, sign-in codes on the priority queue, how an audience becomes a recipient list |
| 28 | [GymSales side of WhatsApp](28-gymsales-side-of-whatsapp.md) | Added 18 December. What happens to a WhatsApp message after Glofox hands it over: provider, session rule, consent notice, templates, statuses, storage |
| 29 | [In-app deep dive](29-in-app-deep-dive.md) | Added in the second pass of 18 December. The member's notification feed in its two implementations, announcements, the staff conversation view, staff tasks that an automation creates; what was not found, with the searches |
| 30 | [Chat deep dive](30-chat-deep-dive.md) | Added in the second pass of 18 December. Conversations over SMS and WhatsApp as the nearest thing to chat, the support tools that receive staff records, words that look like chat and are not; what was not found, with the searches |
| 31 | [Voice deep dive](31-voice-deep-dive.md) | Added in the second pass of 18 December. Call logging on a lead, call tasks for staff, phone call as a consent channel; what was not found, with the searches |
| 32 | [Video deep dive](32-video-deep-dive.md) | Added in the second pass of 18 December. Online classes: the join link a member receives, how it is built and where it travels, the services around it; video on an announcement; what was not found, with the searches |
| 33 | [Forms deep dive](33-forms-deep-dive.md) | Added in the second pass of 18 December. Electronic agreements, waivers and terms, registration and a location's own questions, leads and their sources, the bot check, cancellation requests, services seen by name only; what was not found, with the searches |

## Recommended reading order

1. 00 Executive summary
2. 02 Overall architecture
3. 15 Cross-repository dependencies
4. The deep dive for the channel you care about (03 to 07, 20, 22), then 23 for what `automations` decides before a send
5. 09 Providers and 10 Tenant configuration
6. 12 Reliability and 14 Security
7. 24 Infrastructure and 25 Gateways, then 26 to 28 for the services around the edge, and 29 to 33 for in-app, chat, voice, video and forms
8. 17 Unknowns and gaps

## How evidence is written

Every technical statement points at source. References use one format throughout so they can be checked mechanically:

```
`<repository>/<path-inside-repository>:L<start>-L<end>`
```

Example: `communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198` means lines 110 to 198 of that file in the `communications` repository. All paths are relative to the `glofoxinc/` folder that holds the thirteen Glofox repositories. A path that starts with `gymsales/` is relative to the separate folder that holds the `gymsales` clone.

Line numbers are valid for these commits only. The eight repositories added on 18 December are shallow clones, so only the one commit was available:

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

The second pass of 18 December was made on clones of the thirteen Glofox repositories in the analysis workspace, at the same commits. For two of the five repositories of the first version, whose default branches had moved on, the pinned commit was fetched and checked out. `gymsales` was not read again.

### Confidence labels

| Label | Meaning |
|---|---|
| **CONFIRMED** | Directly supported by implementation that was read. |
| **PARTIALLY VERIFIED** | Some implementation is visible, but the full workflow cannot be established from these repositories. |
| **CONTEXT ONLY** | Mentioned in the transcript or in repository documentation, not confirmed in implementation. |
| **NOT FOUND** | Not identified in the analysed repositories. This is not proof that the capability does not exist elsewhere. |

### Evidence types

Direct code implementation, Configuration, Automated test, Infrastructure definition, Documentation, Meeting transcript.

One statement in the package rests on an outside source and says so where it appears: the end date that Twilio has announced for its Notify product, in [26](26-notifier-pusher-and-horus-sms.md), section D.3. It is not repository evidence.

## Ground rules that were followed

- No application source code was modified. The only files written are in this `docs/communication-architecture/glofox/` folder, which sits outside every repository that was analysed.
- The `gymsales` repository and the `notifier-pusher` package contain environment and key files. None was opened.
- No customer brand is named. Two runtimes of `notifier-pusher` that each serve one customer brand are called "brand runtimes" and were not read. A list of public routes in the Core API holds two route names taken from a customer's name; the file is cited by line range and the names are not reproduced.
- No secret values, API keys, tokens, provider account identifiers, customer mailbox addresses or personal names appear in these documents. Where source contains such values, the document points at the file and line without reproducing the value.
- Vendored code under `communications/vendor/` was read only for the shared messaging contract (`message-libs-go`), because it defines queue names, topic names and event schemas that cross repository boundaries.
- Each repository ships a `semantic-index/` folder written by earlier tooling. It was used for orientation only. Its line numbers had drifted, so every reference here was re-read from the current files.

## Verification performed

Five runs. The first on 17 December 2026 against the 24 files of the first version. The second the same day against 25 files, after the corrections listed below. The third on 18 December 2026 against 30 files, after the extension. The fourth later that day against 31 files, after the second pass. The fifth the same day against all 35 files, after the one document written in the second pass was split into five deep dives. The results shown are those of the fifth run unless a row says otherwise.

The fourth and fifth runs were made in the analysis workspace, on clones of the thirteen Glofox repositories at the pinned commits. The `gymsales` clone is not in that workspace. Its commit was re-read at the end and is unchanged, and none of the 177 references to its 30 files changed, so they rest on the check of the third run.

| Check | Method | Result |
|---|---|---|
| Every analysed repository inventoried | The thirteen Glofox repositories and the `gymsales` path compared with [01](01-repository-inventory.md) | 14 of 14 |
| Source references exist | A read-only script resolved every reference and every evidence-index record. A path must exist with the same letter case, and the file must have at least as many lines as the reference cites | 3,057 references to 643 files, and 45 mentions of a folder. 0 failures among the 2,880 references and 613 files in the thirteen Glofox repositories |
| Source references say what is claimed, evidence index | For each of the 186 code records, the symbol named in the record was searched in the cited lines | 156 records name a symbol. 139 matched in the cited lines, the 23 new records among them. 16 cite a few lines inside the named function, whose declaration is up to 60 lines earlier. 1 names a family of settings and was confirmed by count. The other 30 records name no symbol (route entries, deployment settings). The 8 records in `gymsales` were not checked again |
| Source references say what is claimed, new references | Third run: the 640 references that were not in the first version were matched against an identifier in their own sentence, and every one that did not match was printed beside its sentence and read. Fourth run: the 250 distinct references that were not in the third run were printed as the first and last line of the cited range, and read beside the sentence they support. Fifth run: the references of the five deep dives were compared with those of the document they replace | Third run: 212 matched automatically, 344 were printed and read, 84 had been checked in the second run. Fourth run: 250 printed and read, 218 of them in the document that is now [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md). Fifth run: all 231 references of that document are in the five deep dives; one reference is new to the package, an owner line in a `CODEOWNERS` file, and was read |
| Line numbers still valid | Commit of each repository re-read at the end, in the workspace clones and in the repositories as provided | Unchanged from the table above, for all fourteen |
| Mermaid syntax | Every diagram block parsed with Mermaid 10 | 57 of 57 |
| Markdown links | Every relative link resolved to a file in this folder | 1,153 links, with their section anchors. 0 broken |
| Table shape | Every table row compared with its header for the number of cells | 569 tables. 0 rows with a different number of cells |
| Sensitive content | Pattern scan for provider identifiers, keys, tokens, email addresses, account numbers, addresses of services and webhooks, customer brand names and meeting participants' names | 0 hits. The only long hexadecimal strings are the fourteen commit hashes, and the only web address is the outside source named under Evidence types. Participants' names were taken from the transcript's speaker labels and brand names from runtime, queue, route and deployment names; none appears in the package |
| No source changed | `git status` read without taking locks. Third run: all fourteen repositories. Fourth and fifth runs: the thirteen workspace clones. Of the repositories as provided, the second pass and the split read only the commit identifiers, at the end | No modified, added or deleted file in any of them. The commits of the repositories as provided are unchanged |
| Statements of absence | Second run: fourteen capability topics that the package reports as "not found" were searched by keyword across the first five repositories. Third run: the new statements of absence rest on keyword searches, each named beside the statement or in that document's section on what was not read or not found. Fourth run: one script ran every search behind the new statements across the thirteen Glofox repositories, and its hit counts are in section H of each of [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md). Fifth run: the same script was run again and its output compared with that of the fourth run | Second run: three statements corrected. Third run: 24 searches recorded. Fourth run: 22 searches recorded. Fifth run: identical output. One recorded row was corrected: a word that had been searched, with the 88 files it matched, was missing from the list in [32](32-video-deep-dive.md), section H |
| Nothing lost in the split | Fifth run: every paragraph, table cell, reference and diagram of the document that was split was looked up in the five deep dives and in the summary table of [00](00-executive-summary.md) | 669 paragraphs and cells. 557 are present word for word. The other 112 are headings, pointers to a section that moved, and tables whose rows were shared out among the deep dives; each was read. All 231 references and all three diagrams are present |

The checks of the fourth run led to seven corrections before delivery: one reference to the wrong line, two line ranges, and four statements (where the online class link travels, whether a staff task passes the duplicate guard, how long a queue keeps a message by default, and which registrations start as a warm lead).

The fifth run changed no finding. The split moved text into five documents and renumbered their sections; every pointer to the old sections was rewritten, in the documents and in the evidence index. Two things were added on the way: six ownership rows, read again from `CODEOWNERS` files, and the correction to one recorded search named in the table. One count in the table was also corrected: 8 evidence records cite `gymsales`, not 9; the ninth record of that group cites `communications` and was checked with the others.

What was executed, and why: no application code, test, build or service from the repositories was run. The work used read-only shell commands (list, search, print lines) and, for the checks above, a few short scripts written for this analysis and kept outside the repositories and outside this folder. They were needed because the brief requires that file paths and line references be checked against the actual source files. The only git commands used on the repositories as provided were read-only: `ls-files` to confirm the letter case of a path, `rev-parse` to read the commits, `log` to read a commit date, and `status` with optional locks switched off. For the second pass, the thirteen Glofox repositories were cloned into the analysis workspace and, where needed, the pinned commit was fetched and checked out there; nothing was written to the repositories as provided, where only `rev-parse` was run at the end. One web search was made, for the end date of Twilio Notify; no provider interface was called.

What these checks do not prove: that a statement's interpretation of the code is right. That rests on reading, and on the review of the owning team. The automatic match in the fourth row is a weak test on its own: it shows that the cited lines mention something the sentence names, not that the sentence is true.

### Completeness against the brief

| Item | Status |
|---|---|
| Each discovered capability documented | SMS, email, push, WhatsApp, consent, preferences, templates, the supporting capabilities in [22](22-announcements-and-supporting-capabilities.md), the automation rules in [23](23-automations-send-decisions.md), since 18 December the infrastructure, gateways, the older SMS path, the account emails, audiences and the GymSales side of WhatsApp in [24](24-messaging-infrastructure-and-alerting.md) to [28](28-gymsales-side-of-whatsapp.md), and since the second pass the in-app, chat, voice, video and form-related capabilities in [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md). Not every capability in the analysed repositories has been discovered; see Coverage by code area |
| Major workflows have traceable entry points | Yes; each deep dive has a reading-order table that starts at the entry point |
| Provider integrations have code references | Yes; [09](09-provider-integrations.md) |
| Tenant configuration investigated | Yes; [10](10-tenant-configuration.md) |
| Consent interactions investigated | Yes; [07](07-consent-management-deep-dive.md), [08](08-communication-preferences.md) |
| Storage dependencies investigated | Yes; [11](11-data-storage-and-models.md) |
| Failure handling investigated | Yes; [12](12-reliability-and-error-handling.md), [24](24-messaging-infrastructure-and-alerting.md) |
| Operational tooling investigated | Yes; [13](13-observability-and-operations.md), [24](24-messaging-infrastructure-and-alerting.md) |
| Diagrams reflect verified findings | Each diagram sits beside, or links to, the evidence for its elements |
| Unknowns documented | 27 gaps in [17](17-unknowns-and-gaps.md): 4 closed, 11 narrowed, 12 open |
| Sections incomplete for lack of evidence | Listed at the end of [17](17-unknowns-and-gaps.md) |

Coverage is **not** complete, even inside the analysed repositories. It is deep for `communications` and partial for everything else. The Core API, `automations`, Horus and `gopkg` were read where a traced send path touched them. The eight repositories added on 18 December were read only where they touch member communication, and `gymsales` only for the WhatsApp path. It is also not complete for Glofox communications as a whole: the front ends, several services, the shared infrastructure modules and the MongoDB cluster definitions were not part of the analysis. *Corrected on 17 December 2026: the first version said coverage of the five repositories was complete.*

## Corrections

Made on 17 December 2026. Rows 1 to 3 were found by comparing this package with a separate code-evidence map prepared by a colleague. Rows 4 to 9 were found by the re-check that followed.

| # | What the first version said | What the code shows | Corrected in |
|---|---|---|---|
| 1 | No quiet hours exist | `automations` holds an instant event trigger outside 09:00 to 20:00 location time when the trigger asks for it | 00, 03, 07, 08, 14, 18, 21, 23 |
| 2 | Nothing deduplicates | True for `communications`. `automations` skips a recipient already messaged by the same trigger or campaign message | 00, 03, 04, 12, 18, 23 |
| 3 | Audience selection, enterprise campaigns and the Core API's transactional listeners were left out or named only in passing | Audiences come from a `member-aggregate` service. An enterprise campaign becomes one campaign per location. Twenty listener classes start Core API transactional mail | 04 section C.7, 15, 17 §19, 23 |
| 4 | SMS credits and the WhatsApp allowance are the only volume controls | A workflow trigger run is cancelled above a fixed recipient limit | 00, 10, 23 |
| 5 | No localisation | The Core API renders transactional mail in the location's language | 08, 20, 21 |
| 6 | Dead-letter handling appears only as a comment in a local script | `automations` also holds a triage tool for dead-letter queues, and its trigger events carry a validity window for it | 12, 13, 23 |
| 7 | SMS credits are not refunded once the provider has accepted a message | True for `communications`. Horus has a route on which a caller reports a failed message; Horus then marks it failed and refunds its credits | 03 |
| 8 | Scheduling exists only in `automations` | The Core API also has five time-based transactional triggers. They were not traced | 04, 17 §13, 21 |
| 9 | Coverage of the five repositories is complete | It is not; see the next section | this file |

**Why they happened.** The first pass traced each send from `communications` outward and read the other four repositories only where that path touched them. [17 §15](17-unknowns-and-gaps.md) recorded that the scheduling rules in `automations` had not been read. The package nevertheless stated absences such as "no quiet hours" as if all five repositories had been searched. The checks that were run tested every reference that was cited; nothing tested a statement that something does not exist.

**What changed in the method.** A statement of absence now needs a recorded search across all five repositories, and the coverage table below shows how much of each area stands behind the package.

## What the 18 December extension changed

These are not misreadings of the first five repositories. Each statement was true of what had been read and is not true of the platform, because the answer was in a repository that had not been read. They are listed so that nobody keeps quoting the older wording.

| # | What the package said | What the added repositories show | Changed in |
|---|---|---|---|
| 10 | `notifier-pusher` is probably the source of event-driven transactional notifications | It is not. It sends the SMS of the older Horus path and passes events to partners, a mailing-list provider and GymSales | 00, 02, 15, 18, 26 |
| 11 | Twilio Notify services can be created, but no code sends through them | `notifier-pusher` sends the older SMS path through them | 03, 09, 22, 26 |
| 12 | Nothing in code limits retries, and the queue settings are unknown | A queue allows two receives, then a dead-letter queue that keeps a message 14 days | 02, 03, 04, 12, 13, 16, 18, 24 |
| 13 | No publisher of the priority email attribute | `auth-v2`, for sign-in and verification codes | 04, 12, 27 |
| 14 | The consumer that stores a member's device is not found | The standard consumer of `users`; one device, newest registration wins | 05, 27 |
| 15 | The WhatsApp provider is not visible, and the session window is displayed but not enforced | GymSales sends through Twilio and enforces a 24-hour window for free text | 06, 09, 20, 21, 28 |
| 16 | The staff group-message handler in `push-notifications` is the staff path | In production the route goes to the Core API implementation, which is now traced | 05, 25 |
| 17 | The mailing-list integration was not traced | A webhook in the Core API and tasks in `notifier-pusher`. A subscribe or unsubscribe at the provider sets email consent in Glofox | 07, 08, 09, 22, 26 |
| 18 | All consent writes funnel through one Core API endpoint | Registration in `users` writes on its own path; audience counts read a third copy | 07, 08, 16 |
| 19 | No expiry for email attachments was found | The bucket definition expires objects after seven days | 04, 11, 22, 24 |
| 20 | Which services run where, and what has alarms, cannot be seen | Queue, topic, alarm and gateway definitions are now read | 13, 14, 24, 25 |

**What this says about the method.** The first version drew conclusions about the platform from five repositories and labelled the rest "not provided". That label was accurate, and the gaps were listed, but several sentences read as if the absence had been established. The rule adopted on 17 December, that a statement of absence needs a recorded search, now also carries its scope: every "not found" names the repositories that were searched.

## What the second pass of 18 December changed

The question was whether in-app, chat, voice, video and form-related communication had been missed. Nothing the package had said about them was wrong, but it had said very little: they appeared as single rows inside documents about the four channels. Five statements changed or gained their evidence.

| # | What the package said | What the second pass shows | Changed in |
|---|---|---|---|
| 21 | The Intercom runtime of `notifier-pusher` is a customer-messaging sync and was not read | Read. It copies staff and location records to a support tool for studio staff and skips members. It is not a channel to members | 09, 14, 15, 17, 26, 30 |
| 22 | The task action in `automations` was not read | Read. It creates a task for staff in a task-management service and sends nothing | 01, 17 §15, 23, 29 |
| 23 | Phone calls exist only as a consent channel | Also as two interaction types that staff can log on a lead, and as a task type. Still nothing places a call | 18, 22, 31 |
| 24 | The Core API notification list was not compared with the newer one | Read. A second implementation of the member's list; the production route table still sends two of its paths to the Core API | 05, 17, 25, 29 |
| 25 | The agreement emails and the online class confirmation were single rows in a list of Core API listeners | Traced end to end: the document provider, the links a member receives, webhooks, queues and alarms; and for online classes, the link and the service behind it, whose code was not provided | 04, 09, 10, 11, 14, 15, 20, 24, 25, 32, 33 |

New in the package, with no earlier statement to correct: waivers and terms, a location's own registration questions, lead source capture, the bot check, the cancellation-request email, and eight services or pages that appear by name only. All are in [33](33-forms-deep-dive.md), except two of the eight services: task management is in [29](29-in-app-deep-dive.md) and the live class link service in [32](32-video-deep-dive.md). Four gaps were opened for what could not be read: [17](17-unknowns-and-gaps.md), §24 to §27.

**What this says about the method.** The first two versions followed the channels named in the brief outward from `communications`. A capability that does not send through those channels, or that uses them only for one email, was never on a path that was traced. The second pass started from the question instead: a keyword survey of all thirteen repositories for each area, then a reading of whatever matched. The surveys and what they hit are recorded in section H of each of [29](29-in-app-deep-dive.md) to [33](33-forms-deep-dive.md), so that each "not found" can be repeated.

**One document became five.** The second pass was first written as a single document. It was split the same day into [29](29-in-app-deep-dive.md) for in-app, [30](30-chat-deep-dive.md) for chat, [31](31-voice-deep-dive.md) for voice, [32](32-video-deep-dive.md) for video and [33](33-forms-deep-dive.md) for forms, so that each area can be cited the way a channel is. Each deep dive opens with its own functional overview, as the channel deep dives do, and there is no separate overview document: the table that compares the five areas is in [00](00-executive-summary.md). The numbers 29 to 33 in the table above and in every other document refer to the new files.

## Coverage by code area

Counts of source files, excluding tests, mocks and vendored code. "Cited" is the number of files this package references. It understates what was read in `communications` and is a fair guide elsewhere: an area with few cited files was not read systematically, and a "not found" about it rests on keyword search only.

| Area | Files | Cited in the first version | Cited on 17 December | Cited on 18 December | Cited after the second pass |
|---|---|---|---|---|---|
| `communications/cmd/communications/` | 371 | 135 | 135 | 134 | 138 |
| `communications/cmd/push-notifications/` | 40 | 19 | 19 | 19 | 19 |
| `communications/cmd/communications-reports/` | 26 | 6 | 6 | 6 | 6 |
| `communications/pkg/` | 106 | 10 | 10 | 10 | 10 |
| `automations/executors/` | 131 | 14 | 24 | 24 | 29 |
| `automations/triggers/` | 126 | 0 | 9 | 9 | 11 |
| `automations/infrastructure/` | 146 | 2 | 15 | 15 | 16 |
| `automations/interfaces/` | 86 | 4 | 14 | 14 | 14 |
| `automations/workflows/` | 177 | 1 | 3 | 3 | 4 |
| `automations/common/` | 131 | 1 | 2 | 2 | 3 |
| `api/app/Glofox/Domain/Communications/` | 14 | 3 | 3 | 3 | 3 |
| `api/app/Glofox/Domain/Transactional/` | 125 | 1 | 23 | 23 | 26 |
| `api/app/Glofox/Domain/Notifications/` | 33 | 1 | 1 | 5 | 7 |
| `api/app/Glofox/Domain/Webhooks/` | 5 | 0 | 0 | 5 | 5 |
| `api/app/Glofox/Domain/Integrations/` | 46 | 0 | 0 | 2 | 2 |
| `api/app/Glofox/Domain/Interactions/` | 29 | 0 | 0 | 0 | 6 |
| `api/app/Glofox/Domain/Leads/` | 81 | 0 | 0 | 0 | 9 |
| `horus/app/src/messages/` | 56 | 15 | 16 | 16 | 16 |
| `gopkg/cmd/desk/` | 241 | 9 | 9 | 9 | 12 |
| `gopkg/pkg/clients/sms/` | 24 | 6 | 6 | 6 | 7 |
| `gopkg/cmd/electronic-agreements/` | 136 | 0 | 0 | 0 | 6 |

Areas that the second pass of 18 December 2026 read for the first time:

| Area | Files | Cited |
|---|---|---|
| `api/app/Glofox/Domain/ElectronicAgreements/` | 52 | 7 |
| `api/app/Glofox/Domain/Events/` (classes) | 88 | 4 |
| `api/app/Glofox/Domain/Terms/` | 8 | 1 |
| `api/app/Glofox/Domain/Recaptcha/` | 4 | 1 |
| `gopkg/cmd/live-stream-installer/` | 8 | 2 |
| `gopkg/cmd/webhooks/` | 4 | 1 |

Areas added on 18 December 2026:

| Area | Files | Cited on 18 December | Cited after the second pass |
|---|---|---|---|
| `users/cmd/users/` | 197 | 19 | 22 |
| `users/pkg/` | 90 | 0 | 0 |
| `auth-v2/cmd/auth-v2/` | 35 | 6 | 6 |
| `member-aggregate/cmd/member-aggregate/` | 26 | 7 | 7 |
| `member-aggregate/cmd/audiences/` | 27 | 3 | 3 |
| `glofox/packages/notifier-pusher/src/` | 260 | 27 | 31 |
| `glofox/packages/auth/src/` | 139 | 4 | 4 |
| `gf-app-infra/` (definition, variable and template files) | 75 | 10 | 11 |
| `gf-cloudwatch-alarms/` | 23 | 7 | 7 |
| `gf-routing-infra/` | 31 | 10 | 10 |
| `gf-v3-infra/` | 32 | 3 | 3 |
| `gymsales/app/` (Ruby files; another product) | 1,283 | 28 | 28 |

How to read the last table. The infrastructure repositories have few files, and each of the large ones was searched in full for the queue, topic, alarm and route names in this package, so their low counts understate the coverage. The application repositories are the opposite: `users`, `notifier-pusher`, the login package and above all `gymsales` were read along one path each, and a "not found" about the rest of them rests on keyword search only.

The second pass moved four areas off zero: the Core API `Interactions` and `Leads` folders and its agreements folder, and the agreements service in `gopkg`. Each was read along the paths that reach a member, not as a whole. The areas that are still thin are the next places to read: the rest of those four, the rest of the Core API `Transactional`, `Notifications` and `Integrations` folders, the `automations` workflow and target-finder code, the shared packages of `users`, and the runtimes of `notifier-pusher` that were not opened.

## Known limits of this package

- Queue, topic, alarm and gateway definitions were read on 18 December 2026. Still outside the analysed repositories: the shared Terraform modules they call (topic access policies, the archive subscription, alarm evaluation periods) and the definitions of the MongoDB clusters.
- Runtime data was not inspected. Statements about what is stored describe the code that writes it, not the contents of any database. The same holds for feature-flag values and for the state of any switch.
- Volumes, costs, customer adoption and incident history cannot be derived from source. The IPS template rows that need them are marked unknown. This includes how much traffic each of the two SMS paths carries.
- A route in a route table, a container count in a deployment file and an alarm definition show what is configured. They do not show what is running or used.
- `gymsales` belongs to another product. Only the path that a Glofox WhatsApp message takes through it was read.
- The eight repositories added on 18 December are shallow clones at one commit each. History, branches and open changes were not looked at.
- No front end was analysed. Every statement about a form, a chat view or an in-app screen describes what a server accepts or returns, not what a person sees.
- Eight services or pages that carry part of the in-app, video and form flows are known by name only: the live class link service, task management, a sign-up service, a GoHighLevel integration, an external CRM integration, an integrators API, a backend named `tags` and the agreement viewer.
- For the second pass, `gymsales` was not searched. Whether that product has chat, call or form features is outside this package.
