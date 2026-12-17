# 16 — Architecture diagrams

The five cross-capability diagrams in one place. Every element is backed by evidence in the document named under each diagram. Dashed lines and dashed boxes mark things that are referenced by code but whose own code or configuration was not provided.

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

    subgraph initiators["Who decides to send"]
        AUTO["automations<br/>workflows, campaigns, schedulers"]
        API["Core API<br/>transactional email, legacy push"]
        HORUS["horus<br/>legacy SMS API and reports"]
        NP["notifier-pusher<br/>not provided"]
        USERS["users service<br/>not provided"]
    end

    subgraph bus["Messaging"]
        CMD(["commands topic"])
        EVT(["events topic"])
        WHT(["webhooks topic"])
        QS[["per-channel send queues"]]
        QP[["push_notifications queue"]]
        QW[["communications-webhooks queue"]]
    end

    subgraph delivery["Who delivers"]
        CAPI["communications API"]
        CCON["communications consumers<br/>email, SMS, push, WhatsApp, consent"]
        PN["push-notifications"]
        REP["communications-reports"]
        DESK["gopkg desk"]
    end

    subgraph providers["Providers"]
        TW["Twilio"]
        SG["SendGrid"]
        FCM["Firebase Cloud Messaging"]
        APNS["Apple APNs"]
        GS["GymSales"]
    end

    subgraph stores["Data stores"]
        COREDB[("Core DB")]
        COMMDB[("Communications DB")]
        DESKDB[("Desk DB")]
        PUSHDB[("pusher DB")]
        MYSQL[("MySQL email_report")]
        S3[("S3")]
    end

    DASH --> CAPI
    DASH --> HORUS
    MAPP --> API
    MAPP --> PN
    DESKUI --> DESK
    CAPI --> CMD
    AUTO --> CMD
    API --> CMD
    USERS -.-> CMD
    CMD --> QS --> CCON
    CCON --> TW
    CCON --> SG
    CCON --> GS
    CCON --> EVT
    API --> EVT
    HORUS --> EVT
    EVT --> QP --> PN
    EVT -.-> NP
    PN --> FCM
    PN --> APNS
    TW -. "callbacks" .-> CAPI
    SG -. "events" .-> CAPI
    GS -. "inbound" .-> CAPI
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
```

Source: [02](02-overall-architecture.md), [15](15-cross-repository-dependencies.md).

How to read it: a send starts on the left of the middle row (an initiator), crosses the bus as a command, and is turned into a provider call by a consumer. Provider feedback comes back in through the `communications` API as webhooks. The API and the consumers are the same binary; they are drawn separately because they are deployed separately.

## 2. Cross-repository dependencies

```mermaid
flowchart LR
    API["api"]
    AUTO["automations"]
    COMMS["communications<br/>3 binaries"]
    GOPKG["gopkg<br/>desk"]
    HORUS["horus"]
    LIB["message-libs<br/>shared contract"]
    EXT["not provided:<br/>notifier-pusher, users,<br/>GymSales, Iris, analytics"]

    AUTO -- "commands via SNS" --> COMMS
    AUTO -- "HTTP: consent status" --> COMMS
    AUTO -- "HTTP: member data,<br/>consent update" --> API
    API -- "commands and events via SNS" --> COMMS
    API -- "HTTP: consents, schemas,<br/>moderation, attachments" --> COMMS
    COMMS -- "HTTP: members, locations,<br/>interactions, dictionary" --> API
    COMMS -- "command via SNS:<br/>update user consent" --> API
    COMMS -- "direct read and write" --> COREDB[("Core DB<br/>owned by api")]
    HORUS -- "HTTP: consent, config,<br/>latest message" --> COMMS
    HORUS -- "direct read and write" --> COREDB
    HORUS -- "event via SNS:<br/>SMS_TRIGGERED" --> EXT
    GOPKG -- "HTTP: SMS configuration" --> COMMS
    GOPKG -- "HTTP: credits, bundles" --> HORUS
    COMMS -- "direct read and write" --> DESKDB[("Desk DB<br/>owned by gopkg")]
    COMMS -. "events, HTTP" .-> EXT
    LIB -. "imported by" .-> COMMS
    LIB -. "imported by" .-> API
    LIB -. "imported by" .-> HORUS
```

Source: [15](15-cross-repository-dependencies.md).

Three kinds of coupling are visible: asynchronous messages, synchronous HTTP, and shared databases. The third is the least visible in code review and the hardest to untangle.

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
        GS -.-> WP["WhatsApp provider<br/>not visible"]
    end
```

Source: [09](09-provider-integrations.md), [03](03-sms-deep-dive.md), [04](04-email-deep-dive.md), [05](05-push-notifications-deep-dive.md), [06](06-whatsapp-deep-dive.md).

There is exactly one provider per channel. No failover path exists in code.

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
    end

    W1 --> EP
    W2 --> EP
    W3 --> EP
    W4 --> EP
    W5 --> EP
    W6 --> EP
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
```

Source: [07](07-consent-management-deep-dive.md), [08](08-communication-preferences.md).

Two things to take from it. All writes funnel through one Core API endpoint, which then calls `communications`. Reads do not funnel: email and push look only at the Core DB flags, while SMS and WhatsApp use the resolver that merges both stores.

## 5. Data flow

This diagram follows personal data and message content. Line labels say what travels.

```mermaid
flowchart LR
    MEMBER["Member record<br/>Core DB users"]
    CMDS["Commands<br/>user_id, location_id, content"]
    LEG["Older events<br/>phone numbers or device tokens, content"]
    CONS["communications consumers"]
    PNS["push-notifications"]

    subgraph out["Leaves the platform"]
        TW["Twilio:<br/>phone, text"]
        SG["SendGrid:<br/>email, name, content,<br/>context data"]
        FA["FCM and APNs:<br/>device token, text"]
        GS["GymSales:<br/>phone, user ID, content"]
        AZ["Azure OpenAI:<br/>text for moderation"]
        OBS["Honeycomb, Sentry:<br/>traces and errors"]
    end

    subgraph rest["Stored by communication code"]
        T1[("message_transactions:<br/>phone, SMS body")]
        T2[("sms_inbound_messages:<br/>phone, text")]
        T3[("email_messages:<br/>subject, HTML body")]
        T4[("pusher logs:<br/>device tokens, text")]
        T5[("MySQL pii_data:<br/>name, email, phone, IP")]
        T6[("user_consents_history:<br/>IP addresses")]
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
```

Source: [11](11-data-storage-and-models.md), [14](14-security-and-compliance.md).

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
    Handling --> Queued: technical error, returns after visibility timeout
    ProviderCalled --> Recorded: provider accepted, record written
    ProviderCalled --> Queued: error after provider accepted, duplicate risk
    ProviderCalled --> Queued: provider rejected, retried
    Skipped --> [*]: acknowledged, often with no record
    Recorded --> [*]: acknowledged
    Lost --> [*]
```
