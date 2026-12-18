# 12 — Video deep dive

Confidence for this document: CONFIRMED for what the code and definitions contain at the pinned commits, unless a row says otherwise. Each "not found" rests on a keyword search of the thirteen Glofox repositories with vendored code left out; the searches are listed in section H. `gymsales` belongs to another product and was not searched for this document.

## A. Functional overview

**What the code contains.** Online classes: a join link for each member in the booking confirmation email. A YouTube link on an announcement.

**What was not found.** Video calls, hosting of video, a library of recorded classes. Section H lists what was searched for.

**Related documents.** The booking confirmation is one of the transactional messages in [04](04-email-deep-dive.md), section C.7; its queue and the missing alarm are in [23](23-messaging-infrastructure-and-alerting.md). The neighbouring areas have deep dives of their own: [09](09-in-app-deep-dive.md) for in-app communication, [10](10-chat-deep-dive.md) for chat, [11](11-voice-deep-dive.md) for voice and [13](13-forms-deep-dive.md) for forms.

## B. Architecture and workflow

### B.1 Online classes: what the member receives

A class is "online" when its room is an online room (`api/app/Glofox/Domain/Events/Validation/MongoDBEventIsOnlineValidator.php:L23-L39`). A class can also carry an address for a stream held elsewhere, set by staff when the class is saved (`api/app/Glofox/Domain/Events/Requests/UpsertEventRequest.php:L34`).

| # | Step | Evidence |
|---|---|---|
| 1 | A member books a class. The booking confirmation listener asks for the live link of that booking | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendBookingConfirmation.php:L49-L53` |
| 2 | The link is built only when the class is online. It points at the live class service and names the location, the class and the member, followed by a token | `api/app/Glofox/Domain/Transactional/Messages/Variables/Strategies/LiveEventLink.php:L38-L48`, `api/app/Glofox/Domain/Events/Generators/OnlineEventUrlGenerator.php:L29-L44` |
| 3 | The token is a SHA-256 hash of the class identifier, the member identifier and a shared secret. It contains no time and no random part | `api/app/Glofox/Domain/Events/Generators/OnlineEventUrlGenerator.php:L46-L51`, `api/app/Glofox/Domain/Events/Providers/EventsServiceProvider.php:L57-L61` |
| 4 | With a link, the listener uses the template "online class booking confirmation" in place of the standard one. The link is the template variable `[live_event_link]` | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendBookingConfirmation.php:L51-L58`, `api/app/Glofox/Domain/Transactional/Messages/Variable.php:L107-L110` |
| 5 | The email leaves through the transactional path in [04](04-email-deep-dive.md), section C.7 | See that section |

Staff see the online template in the template list only when the location has the live feature: in the Core API (`api/app/Glofox/Domain/Transactional/Filters/OnlineBookingConfirmationTemplateFilter.php:L26-L39`) and in the copy of that list in `communications` (`communications/cmd/communications/internal/usecases/messages/service.go:L87-L88`, `communications/cmd/communications/internal/usecases/messages/list_mapper.go:L139-L151`).

**The link is built in four places.** The same address and the same hash are written in the Core API generator above, in the Core API's newer bookings code (`api/app/Glofox/Domain/BookingsV2/Commands/OnlineTimeSlotUrlGenerator/GenerateOnlineTimeSlotUrl.php:L30-L59`), and twice in the `booking-api` package of the `glofox` repository, which handles bookings that arrive through a booking partner (`glofox/packages/booking-api/src/Domain/UseCase/CreateIntegrationBooking.ts:L210-L216`, `glofox/packages/booking-api/src/API/Controller/GympassWebhookController.ts:L266-L272`). All four need the same shared secret, so it is held by two services.

**Where else the link goes.** It travels in the "booking finished" events, next to the address of a stream held elsewhere (`api/app/Controller/BookingsController.php:L3894-L3903`, `api/app/Glofox/Domain/Bookings/Events/Listeners/UpdateReservationStatus.php:L93-L107`, `api/app/Glofox/Domain/BookingsV2/Services/MessagesPublisher/BookingsPublisherService.php:L50-L53`); the live class link service in B.2 receives those events. For a booking that came through a booking partner, the link is sent to the partner as the address of the virtual class, once by `booking-api` and again by `notifier-pusher` when it confirms the booking (`glofox/packages/booking-api/src/API/Controller/GympassWebhookController.ts:L274-L283`, `glofox/packages/notifier-pusher/src/Domain/Task/GympassBookingConfirm.ts:L69-L79`). What the partner shows its user was not visible.

No push notification, SMS or WhatsApp message carries the link in the analysed code, and no reminder with the link before the class starts was found (section H, row 4). Whether the member app shows a join button from the booking data is client behaviour and was not visible.

### B.2 Online classes: the services around the link

```mermaid
flowchart LR
    API["Core API<br/>booking confirmation"] -->|"email with join link"| MEMBER["Member"]
    API -->|"class and booking events"| TOPICS(["three topics"])
    TOPICS --> Q[["live-class-link queue<br/>3 receives, then dead-letter queue"]]
    Q --> LCL["live class link service<br/>code not provided"]
    MEMBER -->|"opens the link"| GW["its own gateway<br/>signature check"]
    GW --> LCL
    LCL -.->|"not visible"| STREAM["Stream"]
    INST["live-stream-installer"] -->|"creates the online room"| API
```

| Component | What the definitions show | Evidence |
|---|---|---|
| Live class link service | A function fed by a queue that takes ten event types from three topics: a class created, deleted or updated; a booking created, finished, changed or cancelled; a course booking finished or cancelled. A failing message is received three times, then moved to a dead-letter queue | `gf-app-infra/modules.tf:L881-L905`, `gf-app-infra/modules.tf:L907-L925` |
| Its entry point | A gateway of its own with a request check on a signature header, and its own domain | `gf-app-infra/modules.tf:L927-L946`, `gf-app-infra/variables.tf:L535-L558` |
| Its code | **Not among the analysed repositories.** What the member sees after opening the link, how the token is checked, and whether the stream is hosted or only linked are unknown | Known only from the definitions at `gf-app-infra/modules.tf:L881-L946`; see [30 §24](30-unknowns-and-gaps.md) |
| Alarms | None found for this queue or function (keyword search of `gf-cloudwatch-alarms`) | Section H, row 3 |
| Installer | A small service with one route that creates the online room for a location. The room is visible in lists and cannot be booked directly | `gopkg/cmd/live-stream-installer/usecases/install.go:L39-L41`, `gopkg/cmd/live-stream-installer/usecases/install.go:L85-L91`, `gopkg/cmd/live-stream-installer/interfaces/command/create_online_facility_command.go:L31-L45` |
| Who calls the installer | The Core API, as a task when a location is created | `api/app/Glofox/Domain/Branches/UseCase/InstallGlofoxDigital.php:L23-L31`, `api/app/Glofox/GlofoxServiceProvider.php:L1596-L1603` |
| Feature switch | A flag named `glofox-live` | `gopkg/pkg/flag/interfaces/flags.go:L12`, `communications/cmd/communications/internal/usecases/messages/identifiers.go:L27` |

Class and booking events carry the stream address to other services (`api/app/Glofox/Domain/AsyncEvents/Events/EventCreatedEventPayload.php:L24`, `api/app/Glofox/Domain/BookingsV2/Services/MessagesPublisher/BookingsPublisherService.php:L52-L53`). Owner of the classes and rooms folders: `@glofoxinc/bookings` (`api/CODEOWNERS:L85`, `api/CODEOWNERS:L88`). `gopkg` has no `CODEOWNERS` file, so no owner is named for the installer.

### B.3 Video on an announcement

An announcement of type video must have a video address, and the address must be a YouTube one (`communications/cmd/communications/internal/usecases/announcements/validation/upsert/rules.go:L12-L21`). Glofox stores the address. It does not host, convert or play video.

## C. Where it touches the send paths

| Flow | Channel used | Consent treatment | Template source |
|---|---|---|---|
| Online class join link | Email, transactional | Transactional; see [04](04-email-deep-dive.md) | Location's override or the platform default of the online confirmation template |

## D. Sequence diagrams

### D.1 A member books an online class

Drawn from the steps in section B.1 and the components in section B.2.

```mermaid
sequenceDiagram
    autonumber
    participant M as Member
    participant API as Core API
    participant E as Transactional email path
    participant LCL as Live class link service<br/>code not provided
    M->>API: book a class held in the online room
    API->>API: build the join link: location, class, member and a hash token
    API->>E: booking confirmation with the online class template and the link
    E-->>M: email with the join link
    API-)LCL: booking events, which carry the link
    M->>LCL: open the link, through the service's own gateway
    Note over LCL: What the member sees next, and how the token is checked, is not visible
```

## E. Implementation walkthrough

### Recommended reading order

| Order | File | What to look for |
|---|---|---|
| 1 | `api/app/Glofox/Domain/Transactional/Events/Listeners/SendBookingConfirmation.php:L49-L58` | Where a booking confirmation becomes an online one |
| 2 | `api/app/Glofox/Domain/Events/Generators/OnlineEventUrlGenerator.php:L29-L51` | The join link and its token; three more copies are listed in section B.1 |
| 3 | `gf-app-infra/modules.tf:L881-L946` | Everything known about the live class link service |

## F. Limitations visible in code

Read from code and definitions. Nothing was tested or called.

| Limitation | Evidence | Why it matters |
|---|---|---|
| The join link for an online class is protected by a hash of the class, the member and one shared secret. It never expires and is the same every time it is generated. The formula is written four times, in two services | `api/app/Glofox/Domain/Events/Generators/OnlineEventUrlGenerator.php:L46-L51`, `glofox/packages/booking-api/src/Domain/UseCase/CreateIntegrationBooking.ts:L210-L216` | A forwarded email gives lasting access to that class for that member identity, unless the receiving service adds a check. That service was not provided. Changing the secret means changing two services at once |
| One of the four places writes the text it is about to hash to a debug log line: class, member and the shared secret. The production deployment file sets the log level to info; the development one sets debug | `glofox/packages/booking-api/src/API/Controller/GympassWebhookController.ts:L269`, `glofox/.circleci/deployment-config/booking-api/platform.tfvars:L19`, `glofox/.circleci/deployment-config/booking-api/development.tfvars:L19` | With debug logging on, the secret that protects every join link is in the logs. Whether the environments share one secret was not visible |
| The live class link queue and function have no alarm, while the agreements path has six alarm definitions | Section B.2, and [13](13-forms-deep-dive.md), section B.1 | A failing join-link service would be noticed by members first |

## G. Ownership evidence

| Area | Team handle | Evidence |
|---|---|---|
| Classes and rooms, including the join link generator | `@glofoxinc/bookings` | `api/CODEOWNERS:L85`, `api/CODEOWNERS:L88` |
| `booking-api`, which holds two of the four copies of the link formula | `@glofoxinc/platform` | `glofox/.github/CODEOWNERS:L8` |
| `notifier-pusher`, whose task passes the link to a booking partner | `@glofoxinc/platform` | `glofox/.github/CODEOWNERS:L7` |
| `live-stream-installer` in `gopkg` | Not identified: the repository has no `CODEOWNERS` file | Not applicable |
| The live class link service | Not identified | Not applicable |

## H. Not found, and what was searched

**Not found.** Video calls or one-to-one video sessions, a meeting provider (searched by name), upload or hosting of video, a library of recorded classes, streaming formats and players. Searches: rows 1 and 2 below.

Scope of every search: the thirteen Glofox repositories at the pinned commits; vendored code, package folders, lock files, build output, test fixtures and the `semantic-index` folders left out; letter case ignored. "Hits" names what matched, so that a reader can judge the search.

| # | Topic | Words searched | Hits |
|---|---|---|---|
| 1 | Meetings and video vendors | zoom; twilio video, agora, opentok, tokbox, jitsi, daily.co, whereby, webrtc, google meet, microsoft teams; vimeo, wistia, mux, brightcove, jwplayer, kaltura; hls, video library, vod | None for the meeting and calling names and for the formats. For the hosting names, 3 test files that use an address as sample data, and 88 files in which "mux" is the HTTP router library of the Go services |
| 2 | Video | video, on demand | 37 files: the announcement code, links to walkthrough recordings in three developer guides, and an unrelated credit feature |
| 3 | Alarms for the live class link | live-class-link, live class, lcl, in `gf-cloudwatch-alarms` | None |
| 4 | Other users of the join link | live_event_link, the generator class name, glofoxLiveStreamUrl, liveStreamService, live_stream_service | 36 files: the four places that build the link, the booking confirmation listener, the booking events that carry it, the task that passes it to a booking partner, variable definitions and template lists, two migration scripts for the template, two local environment files that were not opened, and tests |

The searches were run in one script, and the counts above are from that run. Row 3 is not part of that script; it was run on its own against the alarm repository.

Not read:

| Item | Status |
|---|---|
| The live class link service | Not provided |
| The front ends: dashboard, member app, staff app, web portal, kiosk | Not among the analysed repositories. Whether the member app shows a join button from the booking data is client behaviour and was not visible |

## I. IPS template: the features this area touches

The IPS requirements template has six features: SMS, email, push notifications, WhatsApp, communication templates and consent management. Video is not one of them. The rows below are repeated from [33](33-ips-template-prefill-glofox.md), section "Outside the six features of the template", and say where this area would show up if the team fills in the template.

| Area | What Glofox has | Template feature it touches |
|---|---|---|
| Video | An online class sends a join link in the booking confirmation | Email and communication templates |
