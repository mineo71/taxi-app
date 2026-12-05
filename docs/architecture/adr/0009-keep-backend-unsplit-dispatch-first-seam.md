# ADR-0009: Keep the starting backend in one piece; Dispatch is the first seam

- **Status:** Accepted
- **Date:** 2026-12-05

| | |
|---|---|
| **Context** | One team, one deployable ([ADR-0008](0008-modular-monolith-shape.md)). The question is not *whether* the backend will be split one day but *where* the first line goes, and whether to draw it now |
| **Matters most** | A finished trip is charged exactly once (test 1), and a change to how drivers are found can ship without touching money (test 3) |
| **Options** | Split by layer · one service per noun (the ideal C2 as first drawn) · pull out one piece — Dispatch · do not split |
| **Decision** | Do not split now. When we split, the first and only line goes between **Dispatch** (matching + location) and **Core** (everything else) |
| **What it fails** | Test 3 for dispatch changes: tickets like "auto-offline after 3 missed offers" still redeploy everything. Accepted: 3 of 10 tickets, at ≤ 7,500 connections and ≈ 1,700 position updates per second, which one process per zone handles |
| **Revisit when** | API p95 rises above 300 ms because of position traffic, matching p95 approaches 5 s, or a second team takes over drivers and dispatch |

## Context

The full analysis is in [seams.md](../seams.md). In short, ten tickets from the functional requirements were mapped to the seven modules of the starting backend:

- Trips and Payments change together in 4 of 10 tickets; Payments never changes alone.
- Matching and Location change together or alone in tickets 7–9, and those tickets never touch Trips, Payments or Admin.
- Only one ticket (the price boost, FR-8) crosses between them.

The whole backend is built and run by one team ([CON-3](../../requirements/constraints.md)).

## Matters most

Money stays in one program: "trip completed" and the charge are one transaction ([ADR-0006](0006-idempotent-actions-offline-queue-and-outbox.md)). A line through the money — between trips and payments — would keep the charge exactly once (outbox plus an idempotent consumer) but turn everything around it into cross-service calls: order creation reads payment state (debt blocks card orders, [FR-15](../../requirements/functional.md); points cover up to 50%, [FR-16](../../requirements/functional.md)), and a promo code counted against its per-user limit must be released when the trip is cancelled ([FR-33](../../requirements/functional.md)). Any line we draw must leave Trips, pricing and Payments on the same side.

## Options

| Option | Result |
|---|---|
| **A. Split by layer** — API service, logic service, data service | Every ticket touches API, logic and data: 10 tickets, 10 releases of three services. ✗ |
| **B. One service per noun** — order, payment, matching, real-time, notification (the ideal C2 as first drawn) | Tickets 1–4 each need the order and payment services released together; ticket 8 needs matching and real-time. A distributed monolith on day one. ✗ |
| **C. Pull out Dispatch** — matching + location as one service, the rest stays together | Tickets 7–9 ship without Core; money stays in one COMMIT; ticket 6 crosses through a field the other side may ignore. ✓ — but one team owns both sides, so by Conway's law the line would not hold yet |
| **D. Do not split** | Everything passes test 1; test 3 fails for every change, as it already does ([ADR-0008](0008-modular-monolith-shape.md)). ✓ at today's load |

## Decision

**We do not split the starting backend.** The seam is named in advance so that the code is ready for it:

1. **Dispatch** = the matching and location modules. It owns driver positions, driver availability and offers — the Redis geo index and offer timers.
2. **Core** = auth, trips and pricing, payments, admin and notifications. It owns trips, tariffs, money and users.
3. Until the split, the two sides talk only through the modules' public interfaces and the events listed in [seams.md](../seams.md#data-exactly-one-owner). Core never reads the geo index directly; Dispatch never reads trip or payment tables.
4. When a trigger fires, Dispatch is moved out as a strangler fig: router in front, reads before writes, one switch per slice (5% → 50% → 100% of drivers), whole slices rather than layers ([seams.md, section 7](../seams.md#7-how-we-would-move)).

## What it fails

Dispatch changes (tickets 7–9 — 3 of 10) still redeploy the whole backend, including payments. Position updates (≈ 1,700 per second at peak) share processes with API requests.

Acceptable because at the [design load](../../requirements/non-functional.md#design-load) — 7,500 connections and 1,700 updates per second at peak — QAS-3 requires geo search p95 ≤ 50 ms and API p95 ≤ 300 ms in the same process, and the k6 peak test checks exactly that ([QAS-3](../characteristics.md#qas-3-performance-driver-matching-at-peak-load)). If it holds, a split buys nothing measurable.

## Revisit when

- API p95 goes above 300 ms ([NFR-3](../../requirements/non-functional.md)) at peak and the profile shows position handling as the cause.
- Matching p95 approaches 5 s ([NFR-1](../../requirements/non-functional.md)) or load exceeds ≈ 500 orders per minute.
- A second team is formed for drivers and dispatch — then the seam follows the teams and will hold.

Deciding to split does **not** reopen where the line goes: it goes between Dispatch and Core. Trips and Payments stay together.

More than ≈ 20,000 concurrent WebSocket connections is a different trigger: it moves the **connections** out into the real-time service, which holds sockets and owns no data ([ADR-0010](0010-ideal-trip-and-dispatch-services.md)). It is an edge, like the API gateway, not a business seam.

## Consequences

**Positive:**

- No network between modules, no saga, no new failure modes (section 6 of [seams.md](../seams.md#6-what-the-line-would-create)) until they buy something.
- The first extraction is already planned: owner of every piece of data, events across the line, migration order.

**Negative:**

- The last consequence of [ADR-0007](0007-driver-positions-in-redis-only.md) — "the location module has the same boundary as the future real-time service" — is replaced: location goes to Dispatch with matching, and the real-time service only holds connections. The ADR-0007 decision itself (positions only in Redis) stands.
- The Dispatch/Core boundary is a convention inside one codebase; under deadline pressure it can erode. Mitigated by the module linter rule: Core code may not import Dispatch internals or the geo index adapter, and vice versa.
- The [path to the ideal architecture](../starting/README.md#path-to-the-ideal-architecture) changes: matching and location are extracted **together** as Dispatch, instead of location going to the real-time service and matching to its own service.
