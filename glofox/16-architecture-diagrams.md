# 16 — Architecture diagrams

The five cross-capability diagrams in one place. Every element is backed by evidence in the document named under each diagram. Dashed lines and dashed boxes mark things that are referenced by code but whose own code or configuration was not provided.

**Update of 18 December 2026.** All five diagrams, and the lifecycle in section 6, are redrawn to include what the added repositories showed: `users`, `auth-v2`, `notifier-pusher`, `member-aggregate`, the gateways, the queue definitions and the GymSales side of WhatsApp. Boxes that used to say "not provided" for those services are now solid. Section 8 lists the diagrams that live in the new documents.

Conventions used in all diagrams:

- Rounded shapes are SNS topics. Double-bordered boxes are SQS queues. Cylinders are data stores.
- "Core API" is the `api` repository. "Location" and "branch" mean the same thing.
- Environment suffixes on queue and topic names are omitted.

## 1. Overall architecture

```mermaid
flowchart TB
    subgraph clients["Clients"]
        DASH["Staff dashboard and pro app"]
        MAPP["Member app and web portal"]
        DESKUI["Desk internal tool"]
    end

    GW["Gateways<br/>front door, public gateway, routing gateways"]

    subgraph initiators["Who decides to send"]
        AUTO["automations<br/>workflows, campaigns, schedulers"]
        API["Core API<br/>transactional email, group push"]
        HORUS["horus<br/>older SMS API and reports"]
        USERS["users<br/>registration, password reset"]
        AUTHV2["auth-v2<br/>sign-in and verification codes"]
        MA["member-aggregate, audiences<br/>who is in an audience"]
    end

    subgraph bus["Messaging"]
        CMD(["commands topic"])
        EVT(["events topic"])
        WHT(["webhooks topic"])
        QS[["per-channel send queues<br/>and a priority email queue"]]
        QP[["push_notifications queue"]]
        QN[["notifier-pusher queues"]]
        QW[["communications-webhooks queue"]]
    end

    subgraph delivery["Who delivers"]
        CAPI["communications API"]
        CCON["communications consumers<br/>email, SMS, push, WhatsApp, consent"]
        PN["push-notifications"]
        NP["notifier-pusher<br/>older SMS path, partners, mailing list"]
        REP["communications-reports"]
        DESK["gopkg desk"]
    end

    subgraph providers["Providers and outside systems"]
        TW["Twilio"]
        SG["SendGrid"]
        FCM["Firebase Cloud Messaging"]
        APNS["Apple APNs"]
        GS["GymSales<br/>another product"]
        OUT["Mailing-list provider,<br/>partner webhooks"]
    end

    subgraph stores["Data stores"]
        COREDB[("Core DB")]
        COMMDB[("Communications DB")]
        DESKDB[("Desk DB")]
        PUSHDB[("pusher DB")]
        MYSQL[("MySQL email_report")]
        S3[("S3")]
    end

    DASH --> GW
    MAPP --> GW
    GW --> CAPI
    GW --> HORUS
    GW --> API
    GW --> PN
    DESKUI --> DESK
    CAPI --> CMD
    AUTO --> CMD
    AUTO -- "recipients" --> MA
    API --> CMD
    USERS --> CMD
    AUTHV2 --> CMD
    CMD --> QS --> CCON
    CCON --> TW
    CCON --> SG
    CCON --> GS
    GS -- "WhatsApp" --> TW
    CCON --> EVT
    API --> EVT
    USERS --> EVT
    HORUS --> EVT
    EVT --> QP --> PN
    EVT --> QN --> NP
    EVT -- "new member" --> QS
    NP -- "older SMS path" --> TW
    NP --> OUT
    NP --> GS
    PN --> FCM
    PN --> APNS
    PN -- "device registration event" --> USERS
    TW -. "callbacks" .-> CAPI
    SG -. "events" .-> CAPI
    GS -. "inbound" .-> CAPI
    OUT -. "subscribe, unsubscribe" .-> API
    CAPI --> WHT --> QW --> REP
    DESK --> CAPI
    DESK --> TW
    CCON --> COREDB
    CCON --> COMMDB
    CAPI --> DESKDB
    PN --> PUSHDB
    PN --> S3
    REP --> MYSQL
    CCON --> S3
    HORUS --> COREDB
    API --> COREDB
    USERS --> COREDB
    NP --> COREDB
```

Source: [02](02-overall-architecture.md), [15](15-cross-repository-dependencies.md), [24](24-messaging-infrastructure-and-alerting.md), [25](25-gateway-routing-and-exposure.md), [26](26-notifier-pusher-and-horus-sms.md), [27](27-users-auth-and-audience-services.md), [28](28-gymsales-side-of-whatsapp.md).

How to read it: a send starts on the left of the middle row (an initiator), crosses the bus as a command, and is turned into a provider call by a consumer. Provider feedback comes back in through the `communications` API as webhooks. The API and the consumers are the same binary; they are drawn separately because they are deployed separately.

Three things differ from the first version of this diagram. Client calls pass through gateways before they reach any service, and the route tables decide which implementation answers a path. `notifier-pusher` is a second deliverer: it sends the SMS of the older Horus path and passes events to partners and a mailing-list provider. And Twilio is reached from three places: `communications`, `notifier-pusher`, and GymSales for WhatsApp.

## 2. Cross-repository dependencies

```mermaid
flowchart LR
    API["api"]
    AUTO["automations"]
    COMMS["communications<br/>3 binaries"]
    GOPKG["gopkg<br/>desk"]
    HORUS["horus"]
    USERS["users"]
    AUTHV2["auth-v2"]
    NP["notifier-pusher<br/>in the glofox repo"]
    MA["member-aggregate<br/>and audiences"]
    GS["GymSales<br/>another product"]
    LIB["message-libs<br/>shared contract"]
    EXT["not provided:<br/>Iris, analytics,<br/>php-parity, bulk-updates"]

    AUTO -- "commands via SNS" --> COMMS
    AUTO -- "HTTP: consent status" --> COMMS
    AUTO -- "HTTP: member data,<br/>consent update" --> API
    AUTO -- "HTTP: recipients" --> MA
    API -- "commands and events via SNS" --> COMMS
    API -- "HTTP: consents, schemas,<br/>moderation, attachments" --> COMMS
    COMMS -- "HTTP: members, locations,<br/>interactions, dictionary" --> API
    COMMS -- "command via SNS:<br/>update user consent" --> API
    COMMS -- "direct read and write" --> COREDB[("Core DB<br/>owned by api")]
    USERS -- "commands and events via SNS" --> COMMS
    USERS -- "HTTP: schema, consents" --> COMMS
    USERS -- "direct read and write" --> COREDB
    AUTHV2 -- "commands via SNS" --> COMMS
    COMMS -- "event via SNS:<br/>device registration" --> USERS
    HORUS -- "HTTP: consent, config,<br/>latest message" --> COMMS
    HORUS -- "direct read and write" --> COREDB
    HORUS -- "event via SNS:<br/>SMS_TRIGGERED" --> NP
    NP -- "HTTP: SMS configuration" --> COMMS
    NP -- "HTTP: failure report" --> HORUS
    NP -- "HTTP: consent" --> API
    NP -- "HTTP: member sync" --> GS
    NP -- "direct read and write" --> COREDB
    COMMS -- "HTTP: WhatsApp" --> GS
    GS -- "HTTP: inbound replies" --> COMMS
    GOPKG -- "HTTP: SMS configuration" --> COMMS
    GOPKG -- "HTTP: credits, bundles" --> HORUS
    COMMS -- "direct read and write" --> DESKDB[("Desk DB<br/>owned by gopkg")]
    COMMS -. "HTTP" .-> EXT
    LIB -. "imported by" .-> COMMS
    LIB -. "imported by" .-> API
    LIB -. "imported by" .-> HORUS
    LIB -. "imported by" .-> USERS
    LIB -. "imported by" .-> AUTHV2
```

Source: [15](15-cross-repository-dependencies.md).

Three kinds of coupling are visible: asynchronous messages, synchronous HTTP, and shared databases. The third is the least visible in code review and the hardest to untangle. The services added on 18 December follow the same three patterns; `users` and `notifier-pusher` also open the Core database directly.

## 3. Channel to provider

```mermaid
flowchart LR
    subgraph sms["SMS"]
        S1["SendSMSV1 command"] --> S2{"Location has<br/>mixed service?"}
        S2 -- yes --> S3["mixed messaging service"]
        S2 -- no --> S4{"is_marketing?"}
        S4 -- yes --> S5["marketing messaging service"]
        S4 -- no --> S6["transactional messaging service"]
        S3 --> TW["Twilio<br/>location sub-account"]
        S5 --> TW
        S6 --> TW
        H1["SMS_TRIGGERED event<br/>older Horus path"] --> H2["notifier-pusher<br/>Twilio runtime"]
        H2 --> H3["Notify service of the location,<br/>or default credentials"]
        H3 --> TW
    end
    subgraph email["Email"]
        E1["SendEmailV1 command"] --> E2{"Environment is<br/>production-like?"}
        E2 -- no --> E3["test sub-user"]
        E2 -- yes --> E4{"sub_user_type"}
        E4 -- SYSTEM --> E5["system sub-user"]
        E4 -- CUSTOMER --> E6{"Corporate ID in<br/>hardcoded list?"}
        E6 -- yes --> E7["that group's sub-user and domain"]
        E6 -- no --> E8["shared customer sub-user"]
        E3 --> SG["SendGrid"]
        E5 --> SG
        E7 --> SG
        E8 --> SG
    end
    subgraph push["Push"]
        P1["MOBILE_NOTIFICATION_INITIATED event"] --> P2{"Token length"}
        P2 -- "64 or fewer" --> P3{"Namespace certificate<br/>exists in S3?"}
        P3 -- yes --> P4["namespace certificate and topic"]
        P3 -- no --> P5["bundle certificate and topic"]
        P4 --> APNS["Apple APNs"]
        P5 --> APNS
        P2 -- "more than 64" --> FCM["Firebase Cloud Messaging<br/>one project"]
    end
    subgraph wa["WhatsApp"]
        W1["SEND_WHATSAPP command"] --> W2{"content or<br/>template_id?"}
        W2 -- content --> W3["free text"]
        W2 -- template_id --> W4["template fetched from GymSales"]
        W3 --> GS["GymSales"]
        W4 --> GS
        GS --> WP["Twilio<br/>sub-account per WhatsApp number"]
    end
```

Source: [09](09-provider-integrations.md), [03](03-sms-deep-dive.md), [04](04-email-deep-dive.md), [05](05-push-notifications-deep-dive.md), [06](06-whatsapp-deep-dive.md).

There is still one provider per channel: Twilio for SMS on both send paths and, through GymSales, for WhatsApp; SendGrid for email; Firebase and Apple for push. No failover path exists in code. The two SMS paths use different Twilio products, and Twilio has announced an end date for the one the older path uses ([26](26-notifier-pusher-and-horus-sms.md), section D.3, external source).

## 4. Consent and preference interaction

```mermaid
flowchart TB
    subgraph writers["Ways consent changes"]
        W1["Member app, web portal"]
        W2["Dashboard staff"]
        W3["Email unsubscribe:<br/>link, one-click, mail-to"]
        W4["automations unsubscribe link"]
        W5["SMS keyword via Twilio"]
        W6["WhatsApp keyword via GymSales"]
        W7["Schema change:<br/>bulk job"]
        W8["Mailing-list provider:<br/>webhook to the Core API"]
        W9["Mailing-list bulk sync:<br/>notifier-pusher"]
        W10["Registration in users"]
    end

    EP["Core API<br/>PATCH members consent"]
    CSVC["communications<br/>consent service"]
    CORE[("Core DB<br/>users.consent.channel.active<br/>receive_marketing")]
    COMM[("Communications DB<br/>user_consents, history,<br/>location and schema definitions")]

    subgraph readers["Send-time checks"]
        R1["Email send path:<br/>Core DB flags only"]
        R2["Push send path:<br/>Core DB flags only"]
        R3["SMS send path:<br/>resolver, both stores"]
        R4["WhatsApp send path:<br/>resolver, both stores"]
        R5["automations pre-check:<br/>consent-status API, fails closed"]
        R6["horus legacy SMS:<br/>bulk consent-status API"]
        R7["Audience counts:<br/>member-aggregate"]
    end
    COPY[("Member copy for audiences<br/>marketing flags")]

    W1 --> EP
    W2 --> EP
    W3 --> EP
    W4 --> EP
    W5 --> EP
    W6 --> EP
    W8 -- "inside the Core API" --> EP
    W9 --> EP
    W10 -- "member record first" --> CORE
    W10 -- "then, not fatal if it fails" --> CSVC
    EP -- "1. resolve purposes" --> CSVC
    CSVC -- "2. store purposes and history<br/>non-default schema only" --> COMM
    EP -- "3. store active flag" --> CORE
    W7 --> CSVC
    CSVC -- "command: update user consent" --> EP

    CORE --> R1
    CORE --> R2
    CORE --> R3
    COMM --> R3
    CORE --> R4
    COMM --> R4
    R5 --> CSVC
    R6 --> CSVC
    CORE -. "pipeline not in the repositories" .-> COPY
    COPY --> R7
```

Source: [07](07-consent-management-deep-dive.md), [08](08-communication-preferences.md).

Two things to take from it. Every opt-out path funnels through the Core API consent service, which then calls `communications`. Reads do not funnel: email and push look only at the Core DB flags, while SMS and WhatsApp use the resolver that merges both stores.

Added on 18 December 2026: a mailing-list provider can change email consent in both directions (W8, W9); registration in the `users` service is the one writer that does not go through the Core API consent service (W10); and audience counts read a third copy whose freshness is unknown (R7). GymSales also sends a consent notice of its own on WhatsApp, which writes to neither store. Detail in [07](07-consent-management-deep-dive.md), sections C.5 and C.6.

## 5. Data flow

This diagram follows personal data and message content. Line labels say what travels.

```mermaid
flowchart LR
    MEMBER["Member record<br/>Core DB users"]
    CMDS["Commands<br/>user_id, location_id, content"]
    LEG["Older events<br/>phone numbers or device tokens, content"]
    CONS["communications consumers"]
    PNS["push-notifications"]
    NPS["notifier-pusher"]

    subgraph out["Leaves the platform"]
        TW["Twilio:<br/>phone, text"]
        SG["SendGrid:<br/>email, name, content,<br/>context data"]
        FA["FCM and APNs:<br/>device token, text"]
        GS["GymSales:<br/>phone, user ID, content"]
        AZ["Azure OpenAI:<br/>text for moderation"]
        OBS["Honeycomb, Sentry:<br/>traces and errors"]
        ML["Mailing-list provider:<br/>email, name, subscription status"]
        PW["Partners and GymSales member sync:<br/>whole member record"]
        ARC["Topic archive, production:<br/>a copy of commands and events"]
    end

    subgraph rest["Stored by communication code"]
        T1[("message_transactions:<br/>phone, SMS body")]
        T2[("sms_inbound_messages:<br/>phone, text")]
        T3[("email_messages:<br/>subject, HTML body")]
        T4[("pusher logs:<br/>device tokens, text")]
        T5[("MySQL pii_data:<br/>name, email, phone, IP")]
        T6[("user_consents_history:<br/>IP addresses")]
    end

    subgraph other["Stored elsewhere"]
        GST[("GymSales table:<br/>phone, WhatsApp text")]
        COPY[("Member copy for audiences:<br/>name, phone, email, consent flags")]
        DLQ[("Queues and dead-letter queues:<br/>whole commands, up to 14 days")]
    end

    LOGS["Application logs"]

    MEMBER -- "contact details, consent, device" --> CONS
    CMDS --> CONS
    LEG --> PNS
    CONS --> TW
    CONS --> SG
    CONS --> GS
    CONS --> AZ
    PNS --> FA
    CONS --> T1
    CONS --> T3
    TW -- "inbound, status" --> T2
    SG -- "events with encrypted<br/>context data" --> T5
    PNS --> T4
    CONS --> T6
    CONS -- "phone, text, staff records" --> LOGS
    PNS -- "tokens, text, event auth key" --> LOGS
    CONS --> OBS
    PNS --> OBS
    LEG --> NPS
    NPS -- "older SMS path" --> TW
    NPS --> ML
    NPS --> PW
    NPS -- "phones, text, member records" --> LOGS
    GS --> GST
    CMDS --> DLQ
    CMDS -. "partially verified" .-> ARC
    MEMBER -. "pipeline not in the repositories" .-> COPY
```

Source: [11](11-data-storage-and-models.md), [14](14-security-and-compliance.md), and for the elements added on 18 December 2026 [24](24-messaging-infrastructure-and-alerting.md), [26](26-notifier-pusher-and-horus-sms.md), [27](27-users-auth-and-audience-services.md), [28](28-gymsales-side-of-whatsapp.md).

## 6. Supplementary: lifecycle of one command

Not one of the five required diagrams. It is the mental model that makes [12](12-reliability-and-error-handling.md) easier to read.

```mermaid
stateDiagram-v2
    [*] --> Published: initiator publishes to SNS
    [*] --> Lost: publish failed, caller not told
    Published --> Queued: SNS delivers to SQS
    Queued --> Handling: consumer receives
    Handling --> Skipped: no consent, not eligible, blocked, limit reached
    Handling --> ProviderCalled: checks passed
    Handling --> Queued: first technical error, returns after about two minutes
    Handling --> DeadLetter: second failed receive
    DeadLetter --> [*]: kept 14 days, no replay tool found
    ProviderCalled --> Recorded: provider accepted, record written
    ProviderCalled --> Queued: error after provider accepted, duplicate risk
    ProviderCalled --> Queued: provider rejected, retried
    Skipped --> [*]: acknowledged, often with no record
    Recorded --> [*]: acknowledged
    Lost --> [*]
```

## 7. Supplementary: how `automations` decides to request a send

The decisions taken in front of the action executors are drawn in [23](23-automations-send-decisions.md), section B: what starts a send, how the recipient list is built, the recipient limit, the duplicate guard and quiet hours. The diagram was added on 17 December 2026 with the corrections listed in the [README](README.md).

## 8. Diagrams in the documents added on 18 December 2026

| Diagram | Document |
|---|---|
| What two receives means for a command; how alarms are routed | [24](24-messaging-infrastructure-and-alerting.md), sections D.1 and H |
| The path from a client to a service through the two gateway layers | [25](25-gateway-routing-and-exposure.md), section B |
| How an event travels through `notifier-pusher`; the older Horus SMS path as a sequence | [26](26-notifier-pusher-and-horus-sms.md), sections C and D |
| Registration in `users`; the priority email path; how an audience becomes a recipient list | [27](27-users-auth-and-audience-services.md), sections B.2, C.1 and D.2 |
| One outbound WhatsApp message from Glofox to the recipient | [28](28-gymsales-side-of-whatsapp.md), section D |
