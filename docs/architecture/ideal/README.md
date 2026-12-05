# Ideal architecture (target)

The architecture the system grows into after the MVP: high load, several cities, several teams. Every part scales and fails independently, and each technology is chosen for its specific job — Go for dispatch, Kafka for events, a dedicated gateway and real-time service. Service boundaries follow what changes together, read from a [ticket table](../seams.md), not from the nouns in the requirements ([ADR-0010](../adr/0010-ideal-trip-and-dispatch-services.md)).

It is not built on day one. The [starting architecture](../starting/README.md) implements the same requirements with fewer moving parts, and its modules are extracted into these services step by step when measured triggers are reached (see [path to the ideal architecture](../starting/README.md#path-to-the-ideal-architecture)).

## Diagrams

- [C1 — System Context](c1-system-context.md)
- [C2 — Containers](c2-containers.md)
- [C3 — Components of the trip service](c3-trip-service.md)
- draw.io: [`diagrams/taxi-c4-model.drawio`](diagrams/taxi-c4-model.drawio)

## Summary

| | |
|---|---|
| Containers | 11 |
| Server-side deployables | 5: API Gateway, real-time service, trip, dispatch, notification services |
| Languages | Dart, TypeScript, Go, SQL, Protocol Buffers |
| Data stores | PostgreSQL (owned by the trip service), Redis (owned by the dispatch service), Kafka |
| Communication | gRPC for synchronous calls, Kafka for events |
