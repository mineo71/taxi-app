# Architecture

The architecture is described in two versions:

| Version | What it is | Folder |
|---|---|---|
| **Starting** | What we launch the MVP with: a modular monolith in TypeScript, PostgreSQL and Redis. Fits the budget, timeline and team constraints | [starting/](starting/README.md) |
| **Ideal** | The target state for high load and several teams: trip, dispatch and notification services, Go, Kafka, gRPC, a dedicated gateway | [ideal/](ideal/README.md) |

Both implement the same [requirements](../requirements/functional.md). The starting architecture is built so that its modules can be extracted into the ideal services one by one ([path to the ideal architecture](starting/README.md#path-to-the-ideal-architecture)).

## Comparison

| | Starting | Ideal |
|---|---|---|
| Shape | Modular monolith ([ADR-0008](adr/0008-modular-monolith-shape.md)) | Five services along the seams ([ADR-0010](adr/0010-ideal-trip-and-dispatch-services.md)) |
| Containers | 7 | 11 |
| Server-side deployables | 2: backend API, background worker | 5: gateway, real-time, trip, dispatch, notification |
| Languages | Dart, TypeScript, SQL | Dart, TypeScript, Go, SQL, Protobuf |
| Data stores | PostgreSQL, Redis | PostgreSQL, Redis, Kafka |
| Communication inside the backend | In-process calls, Redis job queue | gRPC, Kafka events |
| Infrastructure cost | ≈ $420–910 per month | Several times higher: Kafka cluster, more instances |
| Suited for | MVP, one city, ≈ 10–50 orders per minute | Many cities, hundreds of orders per minute, several teams |

## Architecture characteristics

The three characteristics the architecture is optimised for — availability, fault tolerance and performance — the consequences of leaving out the others, quality attribute scenarios and the resulting changes are in [characteristics.md](characteristics.md).

## Shape and seams

Which shape the starting backend has, which of the three tests it fails and why that is acceptable: [ADR-0008](adr/0008-modular-monolith-shape.md). Where the line would go if we split it — a ticket table, data owners and the one seam worth cutting (Dispatch and Core) — and why we do not cut it yet: [seams.md](seams.md), [ADR-0009](adr/0009-keep-backend-unsplit-dispatch-first-seam.md). The same analysis changed the service boundaries of the ideal architecture: [ADR-0010](adr/0010-ideal-trip-and-dispatch-services.md).

## C4 model

Both versions are described with the **C4 model**: four levels of detail, from the outside view down to the internal structure. Each level zooms into **one** element of the previous level, like zooming in on a map. Each level serves its own audience, so one detailed diagram cannot replace four different ones.

| Level | What it shows | Audience | Starting | Ideal |
|---|---|---|---|---|
| C1 — System Context | The system as a single box, its users and external services. No technologies | Client, business | [C1](starting/c1-system-context.md) | [C1](ideal/c1-system-context.md) |
| C2 — Containers | Separately running apps, services and data stores, each with its technology | Architect, whole team | [C2](starting/c2-containers.md) | [C2](ideal/c2-containers.md) |
| C3 — Components | Internals of the container with the core business logic | Developers | [C3: backend API](starting/c3-backend-api.md) | [C3: trip service](ideal/c3-trip-service.md) |
| C4 — Code | Classes and methods of a component | — | Not drawn: code changes daily and the diagram would go stale faster than it could be updated | |
| Deployment | Zones, instances, replicas and failover in production | Architect, operations | [Deployment](starting/deployment.md) | — |

## Diagrams

All diagrams in the project are drawn in **draw.io**. Each document shows a PNG export, and the editable source is the `.drawio` file next to it. Every diagram has its own legend.

| File | Pages |
|---|---|
| [`starting/diagrams/taxi-c4-model-starting.drawio`](starting/diagrams/taxi-c4-model-starting.drawio) | C1, C2, C3 and deployment of the starting architecture |
| [`ideal/diagrams/taxi-c4-model.drawio`](ideal/diagrams/taxi-c4-model.drawio) | C1, C2, C3 of the ideal architecture |
| [`../requirements/diagrams/taxi-requirements.drawio`](../requirements/diagrams/taxi-requirements.drawio) | Use cases, two sequence diagrams, passenger funnel, trip state machine |

To update a diagram: open the `.drawio` file at [app.diagrams.net](https://app.diagrams.net) (*File → Open From → Device*), edit the page, then *File → Export as → PNG* at 150% zoom and overwrite the PNG with the same name.

### Notation rules

1. **Title** — diagram type, level and system name.
2. **Legend** — what every colour and shape means.
3. **Full element label** — name, type in square brackets, technology, one-sentence description.
4. **Labelled arrow** — what happens and over which protocol. The direction shows the dependency: who calls whom.
5. **No unexplained abbreviations** — the diagram must be readable on its own.

### Legend

| Colour | Meaning |
|---|---|
| Dark blue | Person |
| Blue | Our system or its container |
| Light blue | Component inside a container |
| Grey | External system |
| Cylinder | Data store |
| Dashed border | System or container boundary |

## Architecture decisions

Key decisions are recorded as ADRs: [adr/README.md](adr/README.md).
