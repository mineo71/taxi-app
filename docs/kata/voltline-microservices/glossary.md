# Glossary: Voltline kata

Plain-language explanations of the terms used in the [kata answer](README.md).

## Business terms

| Term | Meaning |
|---|---|
| **Billing** | Everything about charging customers for the service: working out how much they owe and collecting the money. For Voltline: a driver charged 30 kWh in 40 minutes; billing takes the tariff that applied at the start of the session, prices energy and time, creates an invoice line ("session 123, 30 kWh, 450 UAH"), charges the customer's card through the PSP, and for a foreign driver sends a CDR to their provider and checks that the provider paid. In our design the Session & Billing service does this, and it is the only place that decides a session was billed |
| **Settlement** | The end of billing for one session: the money was charged, or the CDR was accepted by the partner. The goal is 99.9% of sessions settled automatically within one hour |
| **Roaming partner** | A foreign e-mobility company Voltline has a roaming contract with; the brief has three. It works like mobile roaming in both directions. A foreign driver taps their own card on a Voltline charger: Voltline decides whether to start, sends the partner a CDR, the partner pays Voltline and bills its driver. A Voltline customer charges abroad on a partner's charger: the partner asks Voltline whether to start, sends Voltline its CDR, and Voltline bills its customer. Partners are slow (p95 ≈ 4 s) and go down without notice |
| **CPO** | Charge Point Operator: the company that runs the chargers. Voltline is a CPO for its own chargers |
| **eMSP** | e-Mobility Service Provider: the company that gives drivers a card or app and bills them. Voltline is an eMSP for its own customers abroad |
| **CDR** | Charge Detail Record: the record of one charging session (energy, time, price) that one company sends another to get paid. Once sent it cannot be changed; mistakes are fixed with a credit CDR |
| **Token** | What identifies a driver at the charger: an RFID card UID or an app account |
| **PSP** | Payment Service Provider: the company that actually charges bank cards (Stripe is one example) |
| **Tariff** | The price rules: per kWh, per minute. The brief requires the tariff that applied at the moment the session started |

## Protocols

| Term | Meaning |
|---|---|
| **OCPP** | Open Charge Point Protocol: how a charger talks to the platform. The charger opens a WebSocket to the backend and keeps it open. Three vendors use version 1.6-J, one uses 2.0.1. The chargers cannot be changed, so the protocol is fixed |
| **OCPI** | Open Charge Point Interface: the roaming protocol between companies. Through it they exchange tokens, CDRs, tariffs and "may this card charge?" requests. Version 2.2.1 |
| **Local authorisation list** | A list of tokens stored on the charger itself (OCPP `SendLocalList`). If a token is in the list, the charger can start in about a second without asking the platform, even when offline |
| **Whitelist type** | How a partner tells us to treat its tokens (OCPI): `ALWAYS` and `ALLOWED` may start from our copy, `ALLOWED_OFFLINE` only when the charger is offline, `NEVER` must be checked with the partner live |
| **Heartbeat** | A small "I am alive" message the charger sends regularly (every 300 s in our estimates). If it stops, the charger is silent and Operations raises an alert |
| **Meter register** | The charger's cumulative energy counter (`Energy.Active.Import.Register`). We bill stop minus start of this counter, so a duplicate or missing interval reading cannot change the bill |

## Architecture terms

| Term | Meaning |
|---|---|
| **Deploy** | Rolling out a new version of a program to the servers people are already using: build the changed code, check it, replace the running version. When a program is replaced, the old one stops and every connection it held drops. That is why the charger connections live in a separate gateway: billing can be deployed every day without dropping a single charger |
| **Microservices** | A style where each service is deployed on its own and owns its own data; no service reads another's database. Here they pay off because 20,000 connections and billing grow and change differently |
| **Maintainability** | How hard the system is to keep running after launch: releasing, fixing, monitoring, being on call. "We pay with maintainability" means microservices made that harder for four engineers: five things to release instead of one, a bug's trail across several services, more places to fail at night |
| **Trust boundary** | The line between what Voltline controls (its AWS account) and what it does not (chargers on LTE, partners, the PSP, people's phones). Everything that crosses it must be authenticated and encrypted |
| **At least once** | A delivery guarantee: a message arrives one or more times, never zero. Duplicates are possible, so the receiver must handle them |
| **Exactly once** | The effect happens one time. In practice it is built from at-least-once delivery plus a receiver that ignores duplicates |
| **Idempotency key** | A unique key sent with a request so that repeating the request has no extra effect. The PSP sees the same key twice and charges only once |
| **Outbox** | A table where a service writes "work to send out" in the same transaction as its own data. A separate process then sends it. Data and the outgoing message can never disagree |
| **Saga** | A way to do a business transaction across several services: a chain of local steps with compensating steps if one fails. Complex; we avoid it by keeping all money in one service |
| **Circuit breaker** | A guard around calls to a failing system: after several failures it stops calling for a while, so one slow partner does not tie up our service |
| **p95** | The 95th percentile: 95% of requests are this fast or faster. "p95 ≈ 4 s" means one request in twenty is slower than 4 s |
| **Availability zone (AZ)** | A separate data centre inside one AWS region. Running in three AZs means one data centre can fail and the system keeps working |

## AWS services

| Term | Meaning |
|---|---|
| **Aurora PostgreSQL** | PostgreSQL that AWS runs for you: the same SQL and drivers, but every write is stored in six copies across three availability zones, failover to a standby is automatic, and backups are taken continuously. No database administration for four engineers. A simpler alternative is RDS for PostgreSQL: cheaper at the start, but fewer copies and slower failover |
| **Kinesis Data Streams** | A managed stream of events. It keeps the order of events per key (per charger for us), keeps events for seven days so they can be read again, and several services can read the same stream |
| **ECS Fargate** | Runs containers without our own servers or Kubernetes; we only say how many copies of each service to run |
| **NLB** | Network Load Balancer: spreads TCP connections across copies of a service and keeps long-lived connections open. Used for the chargers' WebSockets |
| **ALB + WAF** | Application Load Balancer routes HTTPS requests to the right service; Web Application Firewall blocks common attacks. Used for the driver app, the support team and partners |
| **API Gateway WebSocket** | An AWS WebSocket entry we do not use: it closes connections after two hours and after ten minutes of idleness, so chargers would reconnect all the time |
| **AWS CDK** | Infrastructure as code: AWS resources described in TypeScript in the same repository as the services |
| **CloudWatch, X-Ray, OpenTelemetry** | Logs, metrics and traces. With one trace id per session, the path of a session through all services is one query |
