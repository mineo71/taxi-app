# ADR-0010: Ideal architecture — Trip service and Dispatch service

- **Status:** Accepted
- **Date:** 2026-12-05

| | |
|---|---|
| **Context** | The ideal C2 was drawn with six server-side deployables on one shared PostgreSQL. The [seam analysis](../seams.md) shows two of its lines cut through things that change together |
| **Matters most** | Even at full scale, a finished trip is charged exactly once (test 1), and teams can release their service without asking each other (test 3) |
| **Options** | Keep six services as drawn · six services with a database each · five services along the tickets |
| **Decision** | Five services: API gateway, real-time (connections only), **Trip service** (order + pricing + payments), **Dispatch service** (matching + driver positions and availability, Go), notification. Every data store has exactly one owner |
| **What it fails** | Payment isolation: payment code shares a process with trip logic, so the separate network zone of NFR-12 now wraps the whole Trip service. Accepted: no card data is ever stored (tokens only), and 4 of 10 tickets stop being two-service releases |
| **Revisit when** | Payment tickets start to move alone (≥ 3 of 10 in a new ticket table), a separate payments team is formed, or a compliance audit requires payment code in its own deployable |

## Context

The [ideal C2](../ideal/c2-containers.md) as first drawn had an API gateway, a real-time service and four internal services — order, driver matching, payment and notification — all reading and writing one PostgreSQL database, plus Redis and Kafka. The services were taken from the nouns of the requirements.

The ticket table in [seams.md](../seams.md#2-the-ticket-table) checked them against ten real changes:

- **Order + payment.** Tickets 1–4 (cancellation fee, tip, promo code, refund) each need both services released together. Payment never changes alone. Warning sign 1 of a distributed monolith.
- **Real-time + matching.** Driver positions were written to the Redis geo index by the real-time service and read by the matching service — two owners of one piece of data (warning sign 2). Ticket 8 (auto-offline) needs both.
- **One shared PostgreSQL** for all services — nothing stops a JOIN into another service's tables (warning sign 2).

## Matters most

The same as in [ADR-0008](0008-modular-monolith-shape.md) and [ADR-0009](0009-keep-backend-unsplit-dispatch-first-seam.md): money stays in one transaction. In the six-service version, "trip completed" in the order service and "charge the card" in the payment service were two services joined by a Kafka event. The charge could still be exactly once — the outbox plus an idempotent consumer handles that — but everything around it crossed the line: order creation reads payment state (debt blocks card orders, [FR-15](../../requirements/functional.md); points cover up to 50%, [FR-16](../../requirements/functional.md)), and a promo code counted against its per-user limit must be released when the trip is cancelled ([FR-33](../../requirements/functional.md)). And every fee, tip, discount and refund was a two-service release.

## Options

| Option | Test 1: charged exactly once | Test 3: release alone | Team and cost |
|---|---|---|---|
| **Keep six services, one database** (as drawn) | ~ — exactly once through outbox and Kafka, but debt and points are synchronous cross-service reads and promo limits need a compensating call; nothing stops a JOIN instead | ✗ — 4 of 10 tickets release two services | 6 deployables |
| **Six services, one database each** | ~ — the same cross-service reads and compensations, now without the shared database as a shortcut | ✗ — the coupling is in the tickets, not in the database | 6 deployables and 6 databases |
| **Five services along the tickets** | ✓ — trip and money in one service and one database | ✓ — 9 of 10 tickets stay inside one service | 5 deployables |

## Decision

The ideal architecture has **five server-side services**:

| Service | Was | Owns | Why |
|---|---|---|---|
| **API gateway** | API gateway | Nothing — access tokens are validated, not stored; rate-limit counters live in each instance's memory | Unchanged ([ADR-0004](0004-api-gateway-single-entry-point.md)). Login itself moves to the Trip service, so the gateway needs no data store |
| **Real-time service** | Real-time service | Nothing — only the open WebSocket connections | It is an edge, like the gateway: it scales by connections. Driver positions it receives are forwarded to Dispatch; positions and statuses for passengers come back from Dispatch and Kafka |
| **Trip service** | Order service + payment service, plus login | Users, login codes, refresh tokens, trips, tariffs, promo codes, payments, refunds, driver balances — the main PostgreSQL database | Tickets 1–4 change trip and money together. "Trip completed" and the charge job are written in one transaction (outbox). Login (ticket 10) changes rarely and reads and writes users, so it stays here rather than becoming a sixth service; login codes reach the phone as an event to the notification service |
| **Dispatch service** (Go) | Driver matching service + driver positions from the real-time service | Driver positions, availability and offers — the Redis geo index | Tickets 7–9 change matching and location together and never touch money. One owner of the driver's position |
| **Notification service** | Notification service | Delivery state of its own messages | A Kafka consumer; a new channel does not change the sender |

Rules:

1. **Every data store has one owner.** The main PostgreSQL is written and read only by the Trip service; Redis only by Dispatch. Every Kafka topic has exactly one publishing service.
2. **Across the Dispatch/Core line** the services use the requests and events in [seams.md](../seams.md#data-exactly-one-owner): Trip asks Dispatch to find a driver (gRPC); Dispatch publishes "offer accepted", "no driver found", "driver went offline", "driver available"; Trip publishes "trip assigned", "trip completed", "trip cancelled", "driver approved", "driver updated". Both consume the other's events from Kafka; the real-time service consumes trip statuses to push them to passengers.
3. **NFR-12.** The separate network zone for payments ([NFR-12](../../requirements/non-functional.md)) now contains the Trip service. Only the Trip service holds the payment provider's API keys, through the secrets manager.

The order service that ADR-0002 and ADR-0006 mention is the Trip service in this version. Those ADRs stay valid: the monorepo holds five services instead of six, and the outbox moves into the Trip service and is relayed to Kafka. ADR-0007's decision (positions only in Redis) stands; its last consequence — the location module becomes the real-time service — is replaced: location goes to Dispatch.

## What it fails

**Payment isolation (part of AC-6).** Payment code is no longer in a deployable of its own. A remote code execution bug in trip or pricing code now runs in the process that holds the provider keys — which allow refunds.

Why this is acceptable:

- **No card data is ever stored** — only provider tokens ([NFR-12](../../requirements/non-functional.md)). A breach of the Trip service exposes the keys, not cards.
- The restricted network zone, secrets manager and audit log now protect **one** service instead of two; refunds are issued only through an administrator action logged with its author and reason ([FR-32](../../requirements/functional.md)).
- In exchange, 4 of 10 tickets stop being two-service releases, and debt checks, points and promo-code limits become reads and writes inside one transaction instead of cross-service calls and compensations.

**Scaling.** Trip and payment logic scale together. Payments are at most one per trip, so this costs nothing measurable.

## Revisit when

- A new ticket table shows payment tickets moving **alone** in 3 or more of 10 — for example after adding driver payouts or several payment providers.
- A separate payments team is formed.
- A security audit or a payment provider contract requires payment code in its own deployable.

## Consequences

**Positive:**

- The ideal architecture passes the seam test: 9 of 10 tickets stay inside one service, and the one crossing ticket (price boost) goes through a field the other side may ignore.
- Each data store has exactly one owner; no service reads another's data.
- 12 → 11 containers and 6 → 5 server-side deployables: one fewer thing to deploy, monitor and wake up for.
- The starting backend maps onto it directly: Core becomes the Trip service, the matching and location modules become Dispatch ([ADR-0009](0009-keep-backend-unsplit-dispatch-first-seam.md)).

**Negative:**

- Payment code shares the Trip service's process and release cycle (above).
- The Trip service is the biggest service and contains most of the business rules; its internal module boundaries ([ideal C3](../ideal/c3-trip-service.md)) must be kept by discipline.
- The real-time service now depends on Dispatch for positions: one more network hop on the position path, which has to stay within the 1 s target of [NFR-2](../../requirements/non-functional.md).
