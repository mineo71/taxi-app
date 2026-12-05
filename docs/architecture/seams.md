# Finding the seams

[ADR-0008](adr/0008-modular-monolith-shape.md) chose the **shape** of the starting backend: a modular monolith. This document answers the next question: **if we ever split it, where does the line go — and how do we know before we pay for it?**

The rule we use: **things that change together belong together.** A boundary is real only if both sides can ship without asking each other. We do not guess the seam from the nouns in the requirements; we read it from the tickets.

1. [Where we are on the line](#1-where-we-are-on-the-line)
2. [The ticket table](#2-the-ticket-table)
3. [Four warning signs](#3-four-warning-signs)
4. [The seam: Dispatch and Core](#4-the-seam-dispatch-and-core)
5. [The number that would justify the split](#5-the-number-that-would-justify-the-split)
6. [What the line would create](#6-what-the-line-would-create)
7. [How we would move](#7-how-we-would-move)
8. [What changed in the C4 model](#8-what-changed-in-the-c4-model)

## 1. Where we are on the line

```
layered app  →  modular monolith  →  service-based  →  microservices
1 deployable    1 deployable          2–5 deployables     many deployables
1 database      1 database            1 database          1 database each
                     ▲                                      ▲
                 starting                          ideal, as first drawn
                                                   (but with one shared database)
```

| Architecture | Position | On purpose? |
|---|---|---|
| [Starting](starting/README.md) | **Modular monolith.** One codebase run as two processes (backend API and worker) that are always deployed together, one PostgreSQL | Yes — chosen in [ADR-0008](adr/0008-modular-monolith-shape.md) for one team, 1,600 hours and $2,000 per month |
| [Ideal](ideal/README.md), as first drawn | **Between service-based and microservices.** Six server-side deployables, but all of them on one shared PostgreSQL | No — the services were drawn from the nouns in the requirements (order, matching, payment, notification) before anyone checked which of them change together. The ticket table below changed it, see [ADR-0010](adr/0010-ideal-trip-and-dispatch-services.md) |

Event-driven is not on this line: it is about how pieces talk, not how many there are. The starting architecture already uses events for slow work (outbox → job queue, [ADR-0006](adr/0006-idempotent-actions-offline-queue-and-outbox.md)); the ideal uses Kafka.

## 2. The ticket table

Ten changes from the [functional requirements](../requirements/functional.md), written the way they would arrive as tickets. The columns are the modules of the [starting backend](starting/c3-backend-api.md#components); "Notifications" are the push and SMS jobs of the background worker. A dot means the ticket needs a code change in that module.

| # | Ticket | Auth | Trips + pricing | Payments | Matching | Location | Notifications | Admin |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | **Cancellation fee**: ₴50 after 2 min or once the driver has arrived ([FR-9](../requirements/functional.md)) | | ● | ● | | | ● | |
| 2 | **Tip** after the trip: ₴20, ₴50 or up to ₴500 ([FR-17](../requirements/functional.md)) | | ● | ● | | | | |
| 3 | **Promo code −20%** with limits per user and city ([FR-16](../requirements/functional.md), [FR-33](../requirements/functional.md)) | | ● | ● | | | | ● |
| 4 | **Partial refund** for a disputed trip ([FR-32](../requirements/functional.md)) | | ● | ● | | | | ● |
| 5 | **Night multiplier** 23:00–06:00 per city and class ([FR-30](../requirements/functional.md)) | | ● | | | | | ● |
| 6 | **Price boost** +10% that widens the search radius ([FR-8](../requirements/functional.md)) | | ● | | ● | | | |
| 7 | **Driver position every 2 s** instead of 3 s ([FR-10](../requirements/functional.md), [NFR-2](../requirements/non-functional.md)) | | | | | ● | | |
| 8 | **Auto-offline** after 3 missed offers in a row ([FR-21](../requirements/functional.md)) | | | | ● | ● | | |
| 9 | **Driver order filters**: radius, "towards home" ([FR-28](../requirements/functional.md)) | | | | ● | | | |
| 10 | **Sign in with Apple** ([FR-1](../requirements/functional.md)) | ● | | | | | | |
| | **Tickets touching the module** | 1 | 6 | 4 | 3 | 2 | 1 | 3 |

### What moves together

- **Trips and Payments move together.** Every one of the 4 Payments tickets (1–4) also changes Trips. Payments never moves alone: a fee, a tip, a discount and a refund are all rules about a trip's money. → Keep them together.
- **Admin moves with Trips and Payments** (3, 4, 5). The admin panel is a screen over Core's data — tariffs, promo codes, refunds. → Keep it with them.
- **Matching and Location move together or alone** (7, 8, 9), and none of these three touches Trips, Payments or Admin. → **A seam candidate.**
- **Only one ticket crosses that line** (6: the price boost changes the price in Trips and the search radius in Matching).
- **Auth moves alone** (10), but it is one ticket out of ten and login rarely changes. Pulling it out would cost more than it returns. → It stays.

Grouped like this, 6 tickets stay inside Core (1–5, 10), 3 stay inside Dispatch (7–9) and 1 crosses (6).

### The same table against the ideal C2 as first drawn

In the [ideal architecture as first drawn](ideal/c2-containers.md#what-changed-after-the-seam-analysis), Trips was the order service and Payments the payment service — two deployables. Tickets 1–4 would each need **two services released together**: 4 tickets out of 10. That is a distributed monolith on day one — the network, partial failure and no single COMMIT between trip and money, with all the coupling kept.

Driver positions lived in the real-time service and nearest-driver search in the matching service, both reading and writing the same Redis geo index. Ticket 8 would again need two services released together.

## 3. Four warning signs

Every sign is checked from the repository and the diagrams, not by debate.

| Sign | Ideal C2 as first drawn | Starting backend |
|---|---|---|
| 1. Do two services always release in the same change? | **Yes.** Order and payment services: 4 of 4 payment tickets. Real-time and matching: ticket 8 | One deployable — the question does not apply yet. Inside it, Trips and Payments always change together (table above) |
| 2. Does one service read another's database? | **Yes.** All six services share one PostgreSQL; nothing stops a JOIN into another service's tables. Driver positions in Redis are written by the real-time service and read by the matching service — two owners of one piece of data | Each module owns its tables by [convention](starting/c3-backend-api.md#rules-inside-the-monolith), checked by a linter, not physically |
| 3. Does changing a shared library mean redeploying many services? | **Partly.** The shared pricing package ([`packages/shared/pricing.js`](../../packages/shared/pricing.js)) is used by the order service and all three apps. Tariff values are data (FR-30), so only a formula change hits everyone — and the apps ship through store review anyway | Same package, one backend deployable |
| 4. Can you switch one service off and still do anything useful? | **Yes for most.** Payment service off → trips still complete, charges queue (UP-18). Notifications off → ordering works. Matching off → active trips continue | — |

Signs 1 and 2 fire for the ideal architecture. The services were separate at runtime (sign 4 passes) but not separate in change: that is the definition of a distributed monolith.

## 4. The seam: Dispatch and Core

| | **Core** | **Dispatch** |
|---|---|---|
| Modules | Auth, Trips + pricing, Payments, Admin, Notifications | Matching, Location |
| Answers the question | "What is this trip, what does it cost, who pays?" | "Which driver is where, who is free, who gets the offer?" |
| Load | 10–50 orders per minute, 100–500 API requests per second | ≈ 330–1,700 position updates per second, one search per order. The sockets themselves belong to neither side: they stay in the edge (the backend's WebSocket gateway today, the real-time service later) |
| Tickets that stay inside | 1–5, 10 (6 of 10) | 7–9 (3 of 10) |

### Data: exactly one owner

A seam has to cut the data too. If Dispatch leaves but a query in Core still reads the geo index, nothing was cut.

| Data | Owner | Everyone else gets it by |
|---|---|---|
| Driver position, heading, last seen | Dispatch | asking Dispatch (nearest drivers, pickup ETA) · the position stream for the passenger's map |
| Driver availability: offline / available / has an offer / on a trip | Dispatch | asking Dispatch · events "driver went offline", "driver available" |
| Offers and their 15 s timers ([FR-22](../requirements/functional.md)) | Dispatch | events "offer accepted", "offer declined", "no driver found" |
| Trip and its state | Core | asking Core · events "trip assigned", "trip completed", "trip cancelled" |
| Tariffs, prices, boosts, promo codes | Core | asking Core · the boost level is sent with the search request |
| Payments, tips, refunds, driver balance | Core | asking Core |
| Users, driver profiles, car class, flags (child seat, pets) | Core | asking Core · Dispatch keeps a read-only copy of class and flags from "driver approved" / "driver updated" events |

**Who owns the driver's current state?** This is the hardest row. It is split on purpose: **Dispatch owns availability, Core owns the trip.** A driver becomes "on a trip" in Dispatch only because Core announced "trip assigned", and "available" again only because Core announced "trip completed" or "trip cancelled". When the two disagree:

- Dispatch thinks the driver is free, Core has an active trip → Dispatch may send a second offer. Core refuses to assign a driver who already has an active trip (checked in the same transaction as the assignment), so the worst case is a wasted offer, not two trips.
- Dispatch thinks the driver is busy, the trip has ended (an event was lost) → the driver gets no offers. Events leave Core through the outbox (at least once, [ADR-0006](adr/0006-idempotent-actions-offline-queue-and-outbox.md)), and Dispatch periodically reconciles its "on a trip" drivers against Core.

**Ticket 6 — the one that crosses.** Core decides the price and the boost level; Dispatch decides what a boost level means for the search radius. Core sends "search for trip X, boost level 2"; an older Dispatch that does not know boost levels searches with the normal radius. Neither side waits for the other's release.

### Does the seam pass the test?

| Question | Answer |
|---|---|
| Which things change in the same ticket? | Inside Core and inside Dispatch — 9 of 10 tickets stay on one side |
| Who owns this data — exactly one answer? | Yes, for every row above |
| Can the two sides ship on different days? | Yes — tickets 7–9 without Core, 1–5 and 10 without Dispatch, 6 through a field the other side may ignore |
| Which team will own it? | **Today: the same team owns both.** By Conway's law a seam that one team owns drifts back into one thing — nothing stops a shortcut between modules the same people write |

The seam is real in the tickets and in the data. It is missing only the team, and that is why we do not cut it yet.

## 5. The number that would justify the split

"Improve scalability" is not a goal. These are:

| Goal | Today | Why Dispatch would fix it |
|---|---|---|
| Position traffic never slows down ordering: API p95 ≤ 300 ms ([NFR-3](../requirements/non-functional.md)) while positions arrive at peak rate | ≈ 1,700 position updates per second share the Node.js processes with API requests | Dispatch scales by updates and connections; Core by orders |
| Matching p95 stays ≤ 5 s ([NFR-1](../requirements/non-functional.md)) above ≈ 500 orders per minute | 10–50 orders per minute | Dispatch can be scaled — or rewritten in Go if it becomes CPU-bound — without touching money |
| A dispatch change (like tickets 7–9) ships without a Core release | Every change redeploys everything ([ADR-0008](adr/0008-modular-monolith-shape.md)) | Only true once a second team owns dispatch |

More than ≈ 20,000 concurrent WebSocket connections is a different trigger: it moves the connections out into the real-time service, an edge that holds sockets and owns no data — not a business seam.

None of these is reached at the [design load](../requirements/non-functional.md#design-load), so **we do not split** ([ADR-0009](adr/0009-keep-backend-unsplit-dispatch-first-seam.md)). Deciding not to split, with the table to prove it, is a result.

What stays together whatever happens:

- **Trips + pricing + payments** — tangled, and they hold the money. "Trip completed" and the charge stay in one COMMIT.
- **Auth** — rarely changes.
- **Admin** — a screen over Core's data.
- **Notifications** — already a separate process (the worker), consuming Core's events.

## 6. What the line would create

Every line creates new problems at the line. These are the ones Dispatch would add:

| What can happen | Where | Its name and our answer |
|---|---|---|
| Dispatch says "offer accepted", but Core cannot assign the trip (cancelled meanwhile, driver already on a trip) | Dispatch → Core | **Compensation**: Core rejects, Dispatch releases the driver and offers the trip to the next candidate |
| "Offer accepted" arrives twice — is the trip assigned twice? | Dispatch → Core | **Idempotency**: the offer ID is the idempotency key; the second message gets the stored result |
| Dispatch is slow — does "Order" hang? | Core → Dispatch | **Timeout and circuit breaker**: the order is created and shown as "searching"; the 5 s matching target ([NFR-1](../requirements/non-functional.md)) is measured from there |
| "Trip completed" is lost — the driver never gets another offer | Core → Dispatch | **At-least-once delivery** through the outbox plus periodic reconciliation (section 4) |

Today all four are in-process calls inside one transaction or one process, and none of them exists. That is why we draw as few lines as possible.

## 7. How we would move

When a trigger from section 5 fires, the move is a strangler fig, one slice at a time:

1. **Router in front.** Clients already know one address ([ADR-0004](adr/0004-api-gateway-single-entry-point.md)), and the driver's WebSocket stays where it is. The backend's WebSocket gateway becomes the router: for each driver it forwards positions and offer answers either to the old location and matching modules or, over gRPC, to the new Dispatch service. Dispatch never holds sockets.
2. **Reads before writes.** "Who are the nearest available drivers for this point?" is asked of both the old matching module and the new Dispatch, and the answers are compared. Offers move only after the reads match.
3. **One switch per slice.** A setting sends 5% of drivers to the new Dispatch, then 50%, then all — back in one click.
4. **Whole slices, not layers.** Move all of "driver availability" end to end — positions, status, offers — not "the Redis access code". Cutting by layer is as wrong during a move as it was on the diagram.

Halfway must be a state we can live in: Dispatch running for some drivers while the module still serves the rest. That works because Dispatch owns its data (the Redis geo index) from the first day, and Core only ever asks it.

## 8. What changed in the C4 model

| Diagram | Change | Why |
|---|---|---|
| [Starting C2](starting/c2-containers.md) | **No change to the diagram**; only the counts in the text (11 ideal containers, 3 internal services) | We do not split. The ticket table shows Core moves together and Dispatch is not yet worth a deployable |
| [Starting C3](starting/c3-backend-api.md) | The "Becomes in the ideal architecture" column now points at the Trip and Dispatch services | Matching and Location are the future Dispatch; Trips and Payments are the future Trip service |
| [Ideal C2](ideal/c2-containers.md) | **Order + payment services → Trip service. Matching service + driver positions → Dispatch service.** The real-time service keeps only the connections. Each data store has one owner. 12 → 11 containers, 6 → 5 server-side deployables | Tickets 1–4 (sign 1), shared database and two owners of driver positions (sign 2) |
| [Ideal C3](ideal/c3-trip-service.md) | The order service becomes the **trip service** with payment components inside | Follows from the C2 change |

Decisions: [ADR-0009](adr/0009-keep-backend-unsplit-dispatch-first-seam.md) (do not split the starting backend; Dispatch is the first seam) and [ADR-0010](adr/0010-ideal-trip-and-dispatch-services.md) (new service boundaries in the ideal architecture).
