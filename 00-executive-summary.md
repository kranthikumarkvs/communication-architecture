# 00 — Executive summary

## The short version

Glofox has one Go service, **`communications`**, that owns outbound delivery for all four channels on the current path. Senders reach it the same way: publish a command to one SNS topic, which fans out to one SQS queue per channel. The service checks consent, resolves tenant configuration, calls the provider, and records what it can. Older paths that bypass it still exist in code; how much traffic they carry is unknown.

Around that core sit four other repositories:

- **`automations`** (Java) decides *when* to send. It owns workflows, triggers and campaigns, and only publishes commands.
- **`api`** (PHP monolith, "Core API") still owns the user record, the legacy consent fields and transactional email triggers. It is service-level deprecated.
- **`horus`** (TypeScript) is the legacy SMS service. It still owns SMS credit top-ups and SMS reporting.
- **`gopkg`** (Go monorepo) contains **Desk**, the internal support tool backend, which still holds part of the SMS sender registration logic.

```mermaid
flowchart LR
    subgraph Initiators
        AUTO["automations<br/>workflows, campaigns"]
        CORE["api (Core API)<br/>transactional email"]
        DASH["Dashboard and apps<br/>staff sends"]
        HORUS["horus<br/>legacy SMS"]
    end
    TOPIC(["SNS commands topic"])
    subgraph COMMS["communications repository"]
        API["communications<br/>HTTP API"]
        WORK["communications<br/>queue consumers"]
        PUSHSVC["push-notifications"]
        REPORTS["communications-reports"]
    end
    AUTO --> TOPIC
    CORE --> TOPIC
    DASH --> API --> TOPIC
    TOPIC --> WORK
    WORK --> SG["SendGrid"]
    WORK --> TW["Twilio"]
    WORK --> GS["GymSales<br/>WhatsApp"]
    WORK --> EVT(["SNS events topic"]) --> PUSHSVC
    PUSHSVC --> FCM["Firebase FCM"]
    PUSHSVC --> APNS["Apple APNs"]
    SG -. events webhook .-> API
    TW -. status and inbound webhooks .-> API
    GS -. inbound webhook .-> API
    API --> WH(["SNS webhooks topic"]) --> REPORTS
    HORUS -. "SMS_TRIGGERED to events topic, consumer not in these repositories" .-> EVT
```

## Capabilities found

| Capability | Status in code | Provider | Owning repository | Deep dive |
|---|---|---|---|---|
| Email | CONFIRMED | SendGrid (v3 Mail Send REST) | `communications` | [04](04-email-deep-dive.md) |
| SMS send | CONFIRMED | Twilio (one sub-account per location) | `communications` | [03](03-sms-deep-dive.md) |
| SMS inbound and conversations | CONFIRMED | Twilio webhooks | `communications` | [03](03-sms-deep-dive.md) |
| SMS sender registration | CONFIRMED, split across two repositories | Twilio | `communications` and `gopkg` (Desk) | [03](03-sms-deep-dive.md) |
| SMS credits | CONFIRMED, split across three repositories | none (internal ledger) | `communications`, `horus`, `gopkg` | [03](03-sms-deep-dive.md) |
| Push notifications | CONFIRMED | Firebase FCM and Apple APNs | `communications` (`push-notifications` binary) | [05](05-push-notifications-deep-dive.md) |
| WhatsApp | CONFIRMED as a bridge | GymSales HTTP API | `communications` | [06](06-whatsapp-deep-dive.md) |
| Consent management | CONFIRMED | none | `communications` and `api` | [07](07-consent-management-deep-dive.md) |
| Preferences and unsubscribe | CONFIRMED | SendGrid inbound parse for mail-to unsubscribe | `communications`, `automations`, `api` | [08](08-communication-preferences.md) |
| Templates | CONFIRMED, as six separate mechanisms | BeeFree (email designer), GymSales (WhatsApp) | `communications`, `automations`, `api`, `horus` | [20](20-communication-templates-deep-dive.md) |
| Email delivery insights | CONFIRMED | SendGrid event webhook | `communications` (`communications-reports` binary) | [04](04-email-deep-dive.md) |
| Content moderation | CONFIRMED, behind a feature flag | Azure OpenAI | `communications` | [22](22-announcements-and-supporting-capabilities.md) |
| In-app announcements | CONFIRMED; pull-based, nothing is sent | none | `communications` | [22](22-announcements-and-supporting-capabilities.md) |

## The findings that matter most

1. **One contract ties the platform together.** A generated library, `message-libs-go`, defines every topic, queue and event schema. Eight queues feed the `communications` consumers. See [15](15-cross-repository-dependencies.md).
2. **Consent is checked twice for automated sends.** `automations` asks `communications` for consent over HTTP before publishing, then `communications` checks again when it consumes the command. Staff sends are checked once. See [07](07-consent-management-deep-dive.md).
3. **Consent rules differ per channel.** SMS and WhatsApp use the schema-based consent service. Email and push read the Core API member record directly. Transactional email is never consent-checked. See [07](07-consent-management-deep-dive.md).
4. **Consent lives in two places and is kept in step by hand-written sync.** The Core API user document holds a legacy per-channel flag. `communications` holds a purpose-level record. The Core API calls `communications` on every change, and `communications` sends commands back for bulk changes. A failed update still returns success to the client, and the rule for who may change consent differs by request format. See [07](07-consent-management-deep-dive.md).
5. **WhatsApp is not a direct Meta or Twilio integration.** Glofox calls GymSales, which owns templates, conversations and delivery. Glofox adds consent, a monthly allowance and an overage switch.
6. **Tenant email identity is hardcoded.** Three corporate customers have their own SendGrid sub-user, sender addresses and webhook key written into Go constants. Everyone else shares one customer sub-user.
7. **At-least-once delivery with no deduplication on send.** A queue redelivery after a successful provider call can send an SMS or email twice. Only WhatsApp reuses an idempotency key, and only within one handler run. See [12](12-reliability-and-error-handling.md).
8. **No rate limiting, quiet hours or frequency caps exist in the analysed code.** The only volume control is the SMS credit balance and the WhatsApp monthly allowance.
9. **Message history is partial.** SMS has a full transaction ledger. Email is stored only for four staff-initiated source types. The push in-app feed expires after 14 days according to a code comment; the push delivery log has no stated retention. WhatsApp history lives in GymSales.
10. **Legacy paths are still present.** The Core API can fall back to direct SendGrid SMTP and still declares a Twilio webhook and push routes. Horus still exposes SMS send endpoints. Desk still talks to Twilio through its own client.
11. **Many "not sent" outcomes are silent.** No consent, a blocked email domain, an ineligible push recipient or a WhatsApp rejection all acknowledge the command without a record. The email send API answers OK even when it failed to queue a recipient. See [12](12-reliability-and-error-handling.md).
12. **Personal data reaches logs and traces, and some routes rely on network placement for protection.** Phone numbers, message text, device tokens and staff records are logged in several places; one push route has no authentication middleware; webhook signature checks depend on an environment name. These are observations from reading code, not tested vulnerabilities. See [14](14-security-and-compliance.md).

## What the transcript said versus what the code shows

| Transcript statement (16 Dec 2026) | Code | Verdict |
|---|---|---|
| All email is sent through `communications`; sending was removed from Core API | Core API publishes to `communications` first, but keeps a direct SendGrid SMTP fallback when that publish fails: `api/app/Glofox/Domain/Transactional/Sender.php:L91-L101` | PARTIALLY VERIFIED. The fallback path still exists in code. |
| Email uses generic sub-accounts split by traffic type, marketing versus non-marketing | The SendGrid key is chosen by `sub_user_type` and corporate ID. `is_marketing` does not influence it: `communications/cmd/communications/internal/usecases/sendmail/handler.go:L185-L210` | Differs in detail. |
| Three enterprise customers have custom email domains, set up manually | Three corporate IDs are hardcoded, one of them a placeholder marked "on hold": `communications/cmd/communications/internal/usecases/sendmail/mailmanager.go:L26-L39` | CONFIRMED |
| Push was migrated into `communications`; a few endpoints remain in the monolith | A `push-notifications` binary serves legacy routes; Core API still declares push routes: `api/app/Config/routes/2.3/notifications.php:L7-L10` | CONFIRMED |
| SMS sending moved from Horus into `communications` this quarter | Full send path exists in `communications`. Horus still exposes send endpoints that publish `SMS_TRIGGERED` | CONFIRMED that both exist. Which one production traffic uses is unknown. |
| SMS registration is mostly in `communications`, some still in Desk (`gopkg`) | Both are present. Desk also proxies to `communications`: `gopkg/cmd/desk/usecases/communications/http.go:L24-L45` | CONFIRMED |
| One Twilio sub-account per location | `communications/cmd/communications/internal/usecases/messageconfiguration/service.go:L630-L647`. Exception: a shared account for one corporate group in New Zealand | CONFIRMED with one exception |
| WhatsApp reuses the GymSales implementation | `communications/cmd/communications/internal/gymsales/client.go:L22-L28` | CONFIRMED |
| WhatsApp usage is tracked in Glofox with a monthly limit and configurable overage | `communications/cmd/communications/internal/usecases/whatsapp/send/service.go:L465-L515` | CONFIRMED |
| Consent uses regional schemas, supports transactional consent, and the monolith orchestrates | `communications/cmd/communications/internal/usecases/consent/service.go:L132-L139` and `api/app/Glofox/Domain/Users/Services/Consent/ConsentServiceV3.php:L75-L109` | CONFIRMED |
| Automations talks to communications through SQS queues and commands | SNS topic then SQS: `automations/infrastructure/src/main/java/com/glofox/automations/infrastructure/commands/SNSPublisher.java:L47-L81` | CONFIRMED |

## Biggest unknowns

| Unknown | Why it matters | Detail |
|---|---|---|
| The `notifier-pusher` service | The shared contract shows it consumes booking, membership and `SMS_TRIGGERED` events. It is probably the source of event-driven transactional notifications. Its code was not provided. | [17 §1](17-unknowns-and-gaps.md) |
| Production queue configuration | Dead-letter queues, redrive limits and SNS filter policies decide whether failed messages are lost or retried forever. None are in these repositories. | [17 §3](17-unknowns-and-gaps.md) |
| Which SMS send path is live | Horus and `communications` both expose send endpoints. | [17 §2](17-unknowns-and-gaps.md) |
| Volumes and peak load | Not derivable from source. | [17 §9](17-unknowns-and-gaps.md) |
| GymSales internals | Template approval, session-window enforcement and the real WhatsApp provider are outside these repositories. | [17 §5](17-unknowns-and-gaps.md) |

## What this means for a shared platform

- The extraction seam already exists. Anything that can publish the four send commands and answer one consent query could replace the delivery layer without touching `automations`.
- Consent is the hardest part to lift out. It is coupled to the member record in the Core API and to an older request format that is still accepted. The IPS template itself schedules consent last.
- Tenant provisioning (Twilio sub-accounts, sender registration, email domains) is a separate problem from sending and is the least uniform part of the codebase.
