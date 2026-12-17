# Glofox communication architecture — documentation package

Code-first reverse engineering of how Glofox sends and receives SMS, email, push notifications and WhatsApp messages, and how it manages consent and preferences. Written for engineers, architects and product stakeholders who have never worked on Glofox.

| | |
|---|---|
| Prepared | 17 December 2026 |
| Method | Read-only static analysis. No services, tests or scripts from the repositories were executed. No provider APIs were called. |
| Repositories analysed | `api`, `automations`, `communications`, `gopkg`, `horus` (all five folders under `glofoxinc/`) |
| Context used | Meeting transcript of 16 December 2026 (IPS platform alignment) and the IPS Communication Requirements Template. Both are context, not proof. |
| Status | Complete for the code that was provided. Gaps caused by missing repositories and runtime configuration are listed in [17-unknowns-and-gaps.md](17-unknowns-and-gaps.md). |

## Start here

| If you want to… | Read |
|---|---|
| Get the picture in five minutes | [00-executive-summary.md](00-executive-summary.md) |
| Present the architecture to another team | [18-developer-knowledge-transfer-guide.md](18-developer-knowledge-transfer-guide.md) |
| Fill in the IPS requirements template for Glofox | [21-ips-template-prefill-glofox.md](21-ips-template-prefill-glofox.md) |
| Know what could not be verified | [17-unknowns-and-gaps.md](17-unknowns-and-gaps.md) |
| Check a claim against source | [19-evidence-index.md](19-evidence-index.md) |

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
| 16 | [Architecture diagrams](16-architecture-diagrams.md) | The five cross-capability diagrams in one place |
| 17 | [Unknowns and gaps](17-unknowns-and-gaps.md) | Missing repositories, unverified behaviour, questions to ask |
| 18 | [Developer knowledge-transfer guide](18-developer-knowledge-transfer-guide.md) | Walkthrough, glossary, FAQ, 30-minute agenda |
| 19 | [Evidence index](19-evidence-index.md) | Central list of findings with source references |
| 20 | [Communication templates deep dive](20-communication-templates-deep-dive.md) | Additional capability: where message content and templates live |
| 21 | [IPS template pre-fill for Glofox](21-ips-template-prefill-glofox.md) | Findings mapped onto Part A, B and C of the IPS template |
| 22 | [Announcements and supporting capabilities](22-announcements-and-supporting-capabilities.md) | Additional capabilities: in-app announcements, moderation, attachments, conversations |

## Recommended reading order

1. 00 Executive summary
2. 02 Overall architecture
3. 15 Cross-repository dependencies
4. The deep dive for the channel you care about (03 to 07, 20, 22)
5. 09 Providers and 10 Tenant configuration
6. 12 Reliability and 14 Security
7. 17 Unknowns and gaps

## How evidence is written

Every technical statement points at source. References use one format throughout so they can be checked mechanically:

```
`<repository>/<path-inside-repository>:L<start>-L<end>`
```

Example: `communications/cmd/communications/internal/usecases/sendsms/service.go:L110-L198` means lines 110 to 198 of that file in the `communications` repository. All paths are relative to the `glofoxinc/` folder that holds the five repositories.

Line numbers are valid for these commits only:

| Repository | Branch | Commit |
|---|---|---|
| `api` | `master` | `17271b93c08663f273488881cab3ed183859233a` |
| `automations` | `master` | `d84292614ecc45d1ad59b3767e2aff08e0223c28` |
| `communications` | `main` | `a1e8e008652c22b6a1072ec1404465220da827af` |
| `gopkg` | `master` | `c41bf72bf9e34d539466a0b9e4731ac493eae093` |
| `horus` | `master` | `77cfe73265e0d616efecc8a3dace7aa559c635bc` |

### Confidence labels

| Label | Meaning |
|---|---|
| **CONFIRMED** | Directly supported by implementation that was read. |
| **PARTIALLY VERIFIED** | Some implementation is visible, but the full workflow cannot be established from these repositories. |
| **CONTEXT ONLY** | Mentioned in the transcript or in repository documentation, not confirmed in implementation. |
| **NOT FOUND** | Not identified in the analysed repositories. This is not proof that the capability does not exist elsewhere. |

### Evidence types

Direct code implementation, Configuration, Automated test, Infrastructure definition, Documentation, Meeting transcript.

## Ground rules that were followed

- No application source code was modified. The only files written are in this `docs/communication-architecture/glofox/` folder, which sits outside all five repositories.
- No secret values, API keys, tokens, provider account identifiers, customer mailbox addresses or personal names appear in these documents. Where source contains such values, the document points at the file and line without reproducing the value.
- Vendored code under `communications/vendor/` was read only for the shared messaging contract (`message-libs-go`), because it defines queue names, topic names and event schemas that cross repository boundaries.
- Each repository ships a `semantic-index/` folder written by earlier tooling. It was used for orientation only. Its line numbers had drifted, so every reference here was re-read from the current files.

## Verification performed

Run on 17 December 2026 against the final text of all 24 files.

| Check | Method | Result |
|---|---|---|
| Every repository inventoried | Folder listing of `glofoxinc/` compared with [01](01-repository-inventory.md) | 5 of 5 |
| Source references exist | A read-only script on the machine that holds the repositories resolved every reference and every evidence-index record. A path must exist with the same letter case, and the file must have at least as many lines as the reference cites | 796 references to 300 files. 0 failures |
| Source references say what is claimed | Named functions in the reading-order tables and in the evidence index were matched against the cited lines. About 190 further references were printed and read against the sentence they support | 48 of 48 table rows matched. 85 of 91 evidence records matched at the cited lines; the other 6 cite a few lines inside the named function, confirmed by reading |
| Line numbers still valid | Commit of each repository re-read at the end | Unchanged from the table above |
| Mermaid syntax | Every diagram block parsed with Mermaid 10 | 44 of 44 |
| Markdown links | Every relative link resolved to a file in this folder | 404 links. 0 broken |
| Sensitive content | Pattern scan for provider identifiers, keys, tokens, email addresses, account numbers, host names, customer brand names and meeting participants' names | 0 hits. The only long hexadecimal strings are the five commit hashes |
| No source changed | Modification times scanned across the five repositories | No file newer than the checkout, apart from macOS Finder metadata files that this analysis did not write |

What was executed, and why: no application code, test, build or service from the repositories was run. The work used read-only shell commands (list, search, print lines) and, for the checks above, a few short scripts written for this analysis and kept outside the repositories and outside this folder. They were needed because the brief requires that file paths and line references be checked against the actual source files. One read-only `git ls-files` call confirmed the letter case of a path.

What these checks do not prove: that a statement's interpretation of the code is right. That rests on reading, and on the review of the owning team.

### Completeness against the brief

| Item | Status |
|---|---|
| Each discovered capability documented | SMS, email, push, WhatsApp, consent, preferences, templates, and the supporting capabilities in [22](22-announcements-and-supporting-capabilities.md) |
| Major workflows have traceable entry points | Yes; each deep dive has a reading-order table that starts at the entry point |
| Provider integrations have code references | Yes; [09](09-provider-integrations.md) |
| Tenant configuration investigated | Yes; [10](10-tenant-configuration.md) |
| Consent interactions investigated | Yes; [07](07-consent-management-deep-dive.md), [08](08-communication-preferences.md) |
| Storage dependencies investigated | Yes; [11](11-data-storage-and-models.md) |
| Failure handling investigated | Yes; [12](12-reliability-and-error-handling.md) |
| Operational tooling investigated | Yes; [13](13-observability-and-operations.md) |
| Diagrams reflect verified findings | Each diagram sits beside, or links to, the evidence for its elements |
| Unknowns documented | 18 gaps in [17](17-unknowns-and-gaps.md) |
| Sections incomplete for lack of evidence | Listed at the end of [17](17-unknowns-and-gaps.md) |

Coverage is complete for the communication code in the five repositories at the pinned commits. It is not complete for Glofox communications as a whole, because several services and all infrastructure definitions were not provided.

## Known limits of this package

- Production infrastructure (queue redrive policies, SNS subscriptions, scaling rules) is defined outside these repositories. Only application-side settings and Terraform variable files were available.
- Runtime data was not inspected. Statements about what is stored describe the code that writes it, not the contents of any database.
- Volumes, costs, customer adoption and incident history cannot be derived from source. The IPS template rows that need them are marked unknown.
