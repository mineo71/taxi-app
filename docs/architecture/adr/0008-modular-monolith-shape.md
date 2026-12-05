# ADR-0008: Build the starting backend as a modular monolith

- **Status:** Accepted
- **Date:** 2026-12-05

| | |
|---|---|
| **Context** | ≈ 1,600 person-hours, 4–6 months to the MVP, up to $2,000 per month for infrastructure; one city, 10 orders per minute on average and 50 at peak |
| **Matters most** | A passenger can always order a ride, and a finished trip is charged exactly once — never lost, never twice (test 1 and test 2) |
| **Options** | Layered · modular monolith · service-based · microservices · event-driven core |
| **Decision** | Modular monolith: one TypeScript codebase run as two processes (backend API and background worker), one PostgreSQL. External providers are called only behind a timeout, and card charges only from the worker through the outbox |
| **What it fails** | Test 3: every deploy restarts every module and reconnects up to 7,500 WebSockets. Accepted: rollback takes ≤ 15 min of the 43 min monthly downtime budget, and we deploy outside the morning and evening peaks |
| **Revisit when** | Position traffic pushes API p95 above 300 ms, matching p95 approaches 5 s, load passes ≈ 500 orders per minute, or a second team joins → the first line, between Dispatch and Core. More than ≈ 20,000 WebSocket connections → the connections move to a real-time edge |

The table is the whole decision. The sections below show where each row comes from.

## Context

The shape of the starting architecture was chosen in the [component analysis](../starting/README.md#component-analysis) to fit the budget, but it was never recorded as a decision of its own, and nobody said which test it fails. This ADR does that.

Constraints that decide the shape:

- **Team and money.** ≈ 1,600 person-hours at $25–50 per hour ([CON-3](../../requirements/constraints.md)), MVP launch in 4–6 months ([CON-2](../../requirements/constraints.md)), infrastructure up to $2,000 per month ([CON-1](../../requirements/constraints.md)). Spread over 4–6 months that is ≈ 2–2.5 people working full time; the backend's share of the [budget](../../project/budget.md) ($10,000–20,000) is ≈ 200–800 hours. One small team.
- **Load.** One city: 10 orders per minute on average and 50 at peak, 1,500 / 7,500 concurrent WebSocket connections, ≈ 330 / 1,700 driver position updates per second ([design load](../../requirements/non-functional.md#design-load)).
- **Top characteristics.** Availability, fault tolerance and performance ([characteristics](../characteristics.md#2-top-three-and-the-cost-of-the-rest)).

### Which shape our diagrams already have

Two container diagrams already exist, and they are two different shapes:

| Diagram | Closest shape | Where it differs |
|---|---|---|
| [Ideal C2](../ideal/c2-containers.md), as first drawn | **Microservices** — six separately deployed services talking over gRPC and Kafka | All services share **one PostgreSQL database**, which breaks the one rule of microservices ("each service owns its own data"). The Kafka part is event-driven. The [seam analysis](../seams.md) shows that two of its boundaries fail the "changes together" test, see [ADR-0010](0010-ideal-trip-and-dispatch-services.md) |
| [Starting C2](../starting/c2-containers.md), what we launch | **Modular monolith** — one codebase split by business area (trips, matching, location, payments, auth, admin), one database | The background worker is a second process of the same codebase. Slow work leaves the request path through the outbox and a Redis job queue — a small event-driven piece, but the two processes are always deployed together, so it is still one deployable unit |

## Matters most

From the week 4 top three: **a passenger can always order a ride, and a finished trip is charged exactly once.** Availability says "always order"; fault tolerance says "never lost, never twice".

The flow we test every shape on — "order and pay for a ride":

1. Estimate the price — a call to Google Maps (outside our control).
2. Create the trip and find a driver — Redis geo search, offer over WebSocket.
3. Complete the trip — save the final state and the price.
4. Charge the card — a call to the payment provider (outside our control).

This makes two tests critical: **test 1** (the charge must be exactly once on a normal day) and **test 2** (a slow outsider must not stop ordering).

## Options

The three tests from the lecture, run on our system. ✓ — passes, ~ — partly, ✗ — fails.

| | Layered | **Modular monolith** | Service-based (2–3 services) | Microservices (ideal C2 as first drawn) | Event-driven core |
|---|---|---|---|---|---|
| 1 · A normal day | ✓ | **✓** | ✓ | ~ | ✗ |
| 2 · Something breaks | ✗ | **~** | ~ | ✓ | ✓ |
| 3 · Something changes | ✗ | **✗** | ~ | ✓ | ✓ |
| Our team (≈ 2–2.5 people) can build and run it on $2,000 per month | ✓ | **✓** | ~ | ✗ | ✗ |

**Test 1 — a normal day.** The passenger taps "Order", the trip ends, the card is charged.

- Monolith (layered or modular): "trip completed" and the charge job are written in **one COMMIT** through the outbox ([ADR-0006](0006-idempotent-actions-offline-queue-and-outbox.md)); the worker charges with the trip ID as the provider's idempotency key. Exactly once. ✓
- Microservices: the charge itself can still be exactly once — the order service writes "trip completed" to its outbox, Kafka delivers it, and the payment service charges with the trip ID as the idempotency key. What breaks is everything around it. Creating an order must ask the payment service synchronously whether the passenger has an unpaid debt ([FR-15](../../requirements/functional.md)) or points to spend ([FR-16](../../requirements/functional.md)); a promo code counted against its per-user limit at order time must be released by a compensating call when the trip is cancelled ([FR-33](../../requirements/functional.md)). Correct, but no longer simple. ~
- Event-driven core: the passenger wants the price at once and the offer to reach the first driver within seconds ([NFR-1](../../requirements/non-functional.md): p95 ≤ 5 s), but the request becomes "order requested" and the answer has to come back as another event. Duplicate events can charge twice unless every consumer is idempotent. ✗

**Test 2 — something breaks.** The payment provider answers in 30 s instead of 0.3 s. Or a bug in one module leaks memory.

- Modular monolith: the backend never calls the payment provider on a request path — charges run in the worker with a timeout and retries ([UP-18](../../requirements/unhappy-paths.md)), so ordering and the live map keep working. Google Maps is on the request path but behind a circuit breaker with a straight-line × 1.3 fallback ([UP-22](../../requirements/unhappy-paths.md)). **But** a bug in one module — a memory leak in matching, a CPU loop in pricing — takes down the whole backend process, and both instances run the same code. ~
- Layered: the same code, but nothing separates slow work from requests; "payments" lives in every layer. ✗
- Microservices and event-driven: a slow payment service only delays charges; a crash stays inside one service. ✓

**Test 3 — something changes.** A Tuesday-noon deploy of a new admin report. Or 10× passengers on New Year's Eve.

- Modular monolith: the admin report redeploys trips, matching and payments as well. Each instance restarts in turn, and the drivers and passengers connected to it — up to 3,750 of the 7,500 WebSockets at peak — reconnect with backoff. A bad release reaches 100% of backend traffic until it is rolled back. 10× load means copying the whole backend, and PostgreSQL and Redis have one primary each. ✗
- Microservices: deploy the admin endpoints alone; scale only matching and real-time. ✓

**Team.** The ideal C2 as first drawn has 6 server-side deployables, Kafka, gRPC contracts and Go. The [component analysis](../starting/README.md#component-analysis) shows it does not fit 1,600 hours or $2,000 per month. A service-based split (Dispatch + Core, see [ADR-0009](0009-keep-backend-unsplit-dispatch-first-seam.md)) fits the money, but not one team. ✗ / ~

## Decision

The starting backend is a **modular monolith**: one TypeScript codebase run as two processes (backend API and background worker), one PostgreSQL database and Redis. Modules talk through public interfaces and own their tables ([module rules](../starting/c3-backend-api.md#rules-inside-the-monolith)).

Two rules make it pass test 2 for slow outsiders:

- The payment provider is called only from the worker, through the outbox, with the trip ID as the idempotency key.
- Google Maps is called with a timeout and a circuit breaker, with a cached or straight-line fallback.

## What it fails

**Test 3 — something changes.** And test 2 for a bug inside our own code.

Why this is acceptable, in numbers:

- **Deploys.** A rolling deploy of 2 instances never takes ordering down. It only reconnects WebSockets: ≈ 750 per instance on average, 3,750 at peak; the apps reconnect with backoff within seconds. Releases are batched and run outside the morning and evening peaks ([AC-9](../characteristics.md#left-out-and-the-consequence)).
- **A bad release.** Rollback takes ≤ 15 min ([NFR-24](../../requirements/non-functional.md)) of the 43 min monthly downtime budget ([NFR-7](../../requirements/non-functional.md)). Feature flags with a 5% → 25% → 100% rollout ([NFR-26](../../requirements/non-functional.md)) catch most bad features before they reach everyone; they do not catch a crash on startup, which the rolling deploy stops at the first instance.
- **Growth.** Capacity is sized for the 5× peak — 50 orders per minute and 7,500 connections ([NFR-5](../../requirements/non-functional.md)). Headroom differs by dimension: orders can grow ≈ 10× before the 500 orders per minute trigger, connections only ≈ 2.7× before the 20,000 trigger. New Year's Eve at 10× the average is 2× the sized peak — 100 orders per minute, 15,000 connections, ≈ 3,300 position updates per second. The stateless backend scales out by adding instances (that is the ✗: we copy everything, not just the busy part), and it stays below both triggers; PostgreSQL and Redis have to be sized up in advance, because they scale only vertically.

## Revisit when

The same triggers as the [path to the ideal architecture](../starting/README.md#path-to-the-ideal-architecture). Which one fires decides what moves:

| Trigger | What moves |
|---|---|
| Profiling shows position processing pushes API p95 above 300 ms ([NFR-3](../../requirements/non-functional.md)); matching p95 approaches 5 s ([NFR-1](../../requirements/non-functional.md)) or load exceeds ≈ 500 orders per minute; a second team takes over drivers and dispatch | The first business line, between Dispatch and Core ([ADR-0009](0009-keep-backend-unsplit-dispatch-first-seam.md)) |
| More than ≈ 20,000 concurrent WebSocket connections, or profiling shows socket count and memory as the cause of API latency | The connections move to a real-time edge that owns no data ([ADR-0010](0010-ideal-trip-and-dispatch-services.md)) |

## Consequences

**Positive:**

- The critical flow is one program and one transaction: trip state and charge cannot disagree. One log to read when something goes wrong.
- One pipeline and one deployable fit 1,600 hours and $420–910 per month ([cost estimate](../starting/README.md#infrastructure-cost-estimate)).
- Module boundaries match the future services, so extraction is a move, not a rewrite.

**Negative:**

- Module boundaries are only a rule people agreed on. Nothing physically stops a Friday-evening JOIN into another module's tables — only the linter and code review.
- Every change redeploys everything; releases have to be batched and scheduled.
- A crash bug in any module stops all of them until rollback.
