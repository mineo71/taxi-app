# C2 — Container diagram: Taxi ordering system (ideal)

The system is broken down into separate apps and services, each with its own technology: mobile clients, a gateway, a real-time service, three internal services and three data stores. Service boundaries follow the [seam analysis](../seams.md): things that change together live in one service ([ADR-0010](../adr/0010-ideal-trip-and-dispatch-services.md)).

A **container** in C4 is not Docker — it is a separately running unit that executes code or stores data. The test is simple: if it can be stopped and restarted independently of everything else, it is a separate container. A mobile app on a phone is a container too. A library or module inside a process is not.

![C2 — Container diagram (ideal)](diagrams/c2-containers.png)

*Source: [`taxi-c4-model.drawio`](diagrams/taxi-c4-model.drawio), page "C2 — Containers". Open it at [app.diagrams.net](https://app.diagrams.net) to edit.*

## What is on the diagram

**Client row.** Three apps for three roles: passenger and driver apps in Flutter, admin panel in React. They are separate because the scenarios are fundamentally different: the driver needs background location tracking and offline work, the passenger does not. See [ADR-0003](../adr/0003-flutter-and-react-clients.md).

**API Gateway.** The single entry point for all three clients. It takes over what would otherwise be duplicated in every service: token validation, access rights, rate limiting, routing. See [ADR-0004](../adr/0004-api-gateway-single-entry-point.md).

**Real-time service.** Kept separate from the gateway. Regular requests live for a fraction of a second, while a WebSocket connection stays open for hours during a trip. They also scale differently: the gateway by request count, the real-time service by the number of open connections. Like the gateway, it is an edge and owns no data: driver positions it receives are forwarded to the dispatch service; offers come back from dispatch and go to the driver; trip statuses are consumed from Kafka and pushed to the passenger.

**Three internal services.** Split by what changes together, read from the [ticket table](../seams.md#2-the-ticket-table):

- The **trip service** runs a trip from creation to completion and owns its money: pricing, cancellation fees, tips, promo codes, charges and refunds. "Trip completed" and the charge are one transaction. It runs in the separate network zone for payments ([NFR-12](../../requirements/non-functional.md)) and is the only holder of the payment provider's keys.
- The **dispatch service** owns everything about drivers right now: positions, availability and offers. It finds the nearest available car and is written in Go because it is the hottest path under load (≈ 1,700 position updates per second at peak).
- The **notification service** keeps all delivery channels in one place and only consumes events, so a new channel does not change the sender.

**Three data stores, one owner each.** PostgreSQL is the source of truth for users, trips, tariffs and payments, and only the trip service reads or writes it. Redis holds driver positions, availability and offers, which change every few seconds — writing them to a relational database makes no sense, and the Redis geo index finds the nearest drivers in milliseconds; only the dispatch service uses it. Kafka carries asynchronous events between services; every topic has exactly one publishing service. The trip service publishes trip events and consumes driver events; the dispatch service does the opposite; the notification and real-time services only consume.

## Containers

| Container | Technology | Responsibility | Scales by | Requirements |
|---|---|---|---|---|
| Passenger app | Flutter | Ordering, map, payment, rating | — | FR-1 … FR-19 |
| Driver app | Flutter | Accepting orders, navigation, earnings | — | FR-20 … FR-28 |
| Admin panel | React | Moderation, tariffs, analytics | — | FR-29 … FR-34 |
| API Gateway | Node.js | Authentication, authorization, rate limiting, routing | Request count | NFR-3, NFR-11, NFR-13, NFR-14 |
| Real-time service | Node.js, WebSocket | Open connections: receives driver positions, pushes car position and trip status | Open connections | FR-10, NFR-2 |
| Trip service | Node.js | Trip lifecycle, pricing, cancellations, payments, tips, refunds | Number of trips | FR-5, FR-9, FR-15 … FR-18, FR-24, FR-32, FR-37, NFR-12 |
| Dispatch service | Go | Driver positions, availability, offers, finding the nearest available car | Position updates and searches | FR-21, FR-22, FR-28, FR-35, NFR-1 |
| Notification service | Node.js | Push notifications, verification codes | Number of events | FR-1, FR-14 |
| Main database | PostgreSQL | Users, trips, tariffs, payments — owned by the trip service | Read replicas | NFR-10 |
| Cache and geo index | Redis | Driver positions, availability, offers — owned by the dispatch service | Cluster | NFR-1 |
| Message broker | Kafka | Events between services, one publisher per topic | Partitions | NFR-8 |

## What changed after the seam analysis

The first version of this diagram had six server-side services — order, driver matching, payment and notification behind the gateway, plus the real-time service — all on one shared PostgreSQL. The [ticket table](../seams.md#2-the-ticket-table) showed two of those lines cut through things that change together:

| Before | After | Why |
|---|---|---|
| Order service + payment service | **Trip service** | Cancellation fee, tip, promo code and refund (4 of 10 tickets) each needed both services released together. Payment never changed alone |
| Driver matching service + driver positions written by the real-time service | **Dispatch service** | Two services wrote and read the same driver positions in Redis — two owners of one piece of data. Auto-offline after missed offers needed both |
| Real-time service writes positions to Redis | Real-time service **holds connections only** and forwards positions to dispatch | It is an edge, like the gateway, and owns no data |
| One PostgreSQL shared by all services | PostgreSQL **owned by the trip service**, Redis **owned by the dispatch service** | Every piece of data has exactly one owner |
| 12 containers, 6 server-side deployables | 11 containers, 5 server-side deployables | |

The decision and what it costs (payment code now shares the trip service's process) are in [ADR-0010](../adr/0010-ideal-trip-and-dispatch-services.md).

Previous level: [C1 — System Context](c1-system-context.md). Next level: [C3 — Components](c3-trip-service.md).
