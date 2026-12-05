# C3 — Component diagram: Trip service (ideal)

A **component** is a logically grouped block of code inside one container: a package, a module, a set of classes behind a common interface. It does not run on its own; it lives in the same process as the other components of the container.

At the C3 level only **one** container is opened up. The trip service was chosen because it holds the core business logic: the trip, its price and its money. It joins what used to be the order service and the payment service, because every change to fees, tips, discounts or refunds touched both ([ADR-0010](../adr/0010-ideal-trip-and-dispatch-services.md), [seams](../seams.md)). The dispatch service is mostly a geo index with ranking rules, and the notification service forwards events to the push provider.

![C3 — Component diagram: trip service (ideal)](diagrams/c3-trip-service.png)

*Source: [`taxi-c4-model.drawio`](diagrams/taxi-c4-model.drawio), page "C3 — Components". Open it at [app.diagrams.net](https://app.diagrams.net) to edit.*

## Components

| Component | Role |
|---|---|
| Trip controller | Accepts requests from the gateway, validates input, passes the command on. Contains no business logic — it only turns a request into a call |
| Event consumer | Receives the dispatch service's events from Kafka — offer accepted, no driver found, driver went offline — and passes them to the lifecycle manager. Each event is applied once: the offer ID is the idempotency key |
| Trip lifecycle manager | The heart of the service. Implements the trip state machine and prevents impossible transitions. Coordinates the other components |
| Price calculator | Pure calculation: tariff, distance, time, waiting, boost, surge multiplier, promo code. Kept separate because pricing rules change most often |
| Cancellation handler | Decides whether to charge a fee based on timing and whether the driver has already set off |
| Payment manager | Charges for trips, cancellation fees and tips; partial and full refunds; a passenger's unpaid debt ([FR-15](../../requirements/functional.md)). Uses the trip ID as the payment provider's idempotency key and deduplicates provider webhooks by payment ID. The charge for a completed trip is never made on the request path: the lifecycle manager writes a charge job to the outbox, and the outbox relay runs it |
| Repository | Knows the database schema. Saves the trip state and its outbox events (charge job, trip events) in one transaction. Everything else works with domain objects and never sees SQL |
| Outbox relay | Reads unsent outbox rows (`FOR UPDATE SKIP LOCKED`), publishes trip events to Kafka and runs charge jobs through the payment manager ([ADR-0006](../adr/0006-idempotent-actions-offline-queue-and-outbox.md)). The only other component that touches the database, and only the outbox table |
| Dispatch service client | Adapter to the dispatch service over gRPC: "find a driver for this trip, boost level N" |
| Maps service client | Adapter to the external maps API over HTTP |
| Payment gateway client | Adapter to the payment provider over HTTP. The only component that holds the provider's API keys |

## Layers

The components fall into three layers, which is visible from their position on the diagram:

1. **Entry points** — the controller (requests) and the event consumer (events).
2. **Pure logic** that knows nothing about the outside world — the lifecycle manager, price calculator, cancellation handler, payment manager.
3. **Adapters** to everything external — the repository, outbox relay, clients.

Dependencies only point downwards. The logic does not depend on the database or protocols; the adapters adapt to the logic instead. This is hexagonal architecture (ports and adapters).

## Trip states

The lifecycle manager allows only these transitions:

![Trip state machine](../../requirements/diagrams/trip-states.png)

*Source: [`taxi-requirements.drawio`](../../requirements/diagrams/taxi-requirements.drawio), page "Trip states". Open it at [app.diagrams.net](https://app.diagrams.net) to edit.*

## External service failure

If the dispatch service or the maps API is unavailable, the adapter returns an error, the lifecycle manager puts the trip on hold or cancels it, and the passenger is notified. If the payment gateway is unavailable, the trip still completes and the charge stays in the outbox until the provider answers ([UP-18](../../requirements/unhappy-paths.md)). Adapters are separated precisely for this kind of isolation.

Why external service clients are components rather than containers: they are code inside the same process, not a separately running program. The container is the dispatch service itself.

Previous level: [C2 — Containers](c2-containers.md).
