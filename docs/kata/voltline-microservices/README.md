# Architecture kata: Voltline CNOP, microservices

The kata "Voltline CNOP" (Charging Network Operations Platform), **Card 2 · Microservices**. The assignment is not to decide whether microservices are the right style. It is to build the strongest version of the platform in that style and be honest about what it costs.

Presented on 14 December 2026, eight minutes. Plain-language explanations of the terms used here are in the [glossary](glossary.md).

## Contents

- [The brief in short](#the-brief-in-short)
- [Our answer in one paragraph](#our-answer-in-one-paragraph)
- [Why microservices here](#why-microservices-here)
- [Container diagram](#container-diagram)
- [1. Three characteristics, ranked](#1-three-characteristics-ranked)
- [2. Containers](#2-containers)
- [3. Where the money decision lives](#3-where-the-money-decision-lives)
- [4. Three moves and their price](#4-three-moves-and-their-price)
- [5. The row where we score 1](#5-the-row-where-we-score-1)
- [Technology stack](#technology-stack)
- [Pros and cons](#pros-and-cons)
- [Attack questions and answers](#attack-questions-and-answers)
- [Load in numbers](#load-in-numbers)
- [Five-month plan](#five-month-plan)
- [Eight-minute talk](#eight-minute-talk)
- [What the protocols and AWS say](#what-the-protocols-and-aws-say)
- [Same patterns as in taxi-app](#same-patterns-as-in-taxi-app)

## The brief in short

Voltline runs 2,400 public EV chargers in Ukraine and wants 20,000 in three years. The chargers come from four vendors and keep a WebSocket open to the backend: three vendors speak OCPP 1.6-J, one speaks OCPP 2.0.1. They sit on LTE modems and drop offline for minutes, and they keep charging and metering while nobody is listening.

| Problem today | Goal |
|---|---|
| 11 s from card tap to cable lock (p95) | Under 3 s |
| Nightly CSV billing, three days of manual reconciliation, 4% of sessions go to a human | 99.9% of sessions settled automatically within one hour |
| Energy delivered while offline can be lost or billed twice | Zero revenue loss: billed exactly once |
| Roaming partners are slow (p95 ≈ 4 s) and go down without notice | Partner outages must not stop Voltline's own customers charging |
| 2,400 chargers | 20,000 chargers without re-platforming |

Constraints: AWS only, five months to production, the chargers cannot be changed, and the platform team is four engineers including on-call.

What to hand in: three ranked characteristics with tests, a container diagram with the trust boundary, the one component that decides a session was billed, three design moves with their price, and the row where the style scores 1 with a plan.

## Our answer in one paragraph

Five services. One of them, the Charger gateway, holds all 20,000 charger connections and knows nothing about money. Only Session & Billing decides that a session is billed, and it does so with one `COMMIT` in its own database, not with a saga. Authorisation never waits for a roaming partner, so the start path fits into about 1.95 s. We pay with maintainability: five services for four engineers is the row where we score 1, and we have a plan for the day it bites.

## Why microservices here

The card was assigned to us, but in this problem microservices have one real advantage: **the service that holds charger connections is separate from the service that handles money.**

| | Charger connections | Billing |
|---|---|---|
| How many | 20,000 open connections at once | ≈ 3 finished sessions per second at peak |
| What they need | memory to hold connections | a reliable database and transactions |
| How often the code changes | rarely, the charger protocol is fixed | often: tariffs, rules, reconciliation |

In one program, every billing release would restart the process and drop all 20,000 chargers, and the whole program would have to be copied just to hold more connections. Split apart, billing can be released every day without touching a single charger, and each part grows on its own axis.

The trap of microservices is spreading money across services, because then "exactly once" needs distributed transactions. We avoid it on purpose: everything about money lives in one service.

## Container diagram

![Container diagram](diagrams/voltline-containers.png)

Source: [diagrams/voltline-containers.drawio](diagrams/voltline-containers.drawio).

Every service has its own database, and no service reads another service's database: only APIs and events. All five databases are separate databases in one Aurora PostgreSQL cluster, and each service has its own database user with no rights on the others.

| Database | Owner | What is inside |
|---|---|---|
| Tokens DB | Authorisation | Customers, their cards and tokens; partner tokens pushed over OCPI |
| Gateway DB | Charger gateway | Which gateway task holds which charger's connection; OCPP 1.6 transaction ids |
| Billing DB | Session & Billing | Sessions, meter readings, tariff versions, invoice lines, outbox |
| Roaming DB | Roaming | Partners, OCPI credentials, the status of every CDR, partner settlement |
| Ops DB | Operations | The latest status of every charger for the live map, open alerts |

Kinesis is not a database but transport: the `charger-events` stream carries charger events, and `domain-events` carries business events between services (`SessionPriced`, `TokenChanged`, `ForeignCdr` for our drivers' sessions abroad).

## 1. Three characteristics, ranked

Money first, then starting a session, then 20,000 connections. A lost kWh is lost revenue and breaks the "zero revenue loss" goal. A customer standing at a cable will not wait. 20,000 chargers is a three-year horizon: the gateway adds tasks, it does not get rewritten.

| # | Characteristic | Test: how we know it held | Number |
|---|---|---|---|
| 1 | **Data integrity** (money) | A simulator sends a six-hour offline backlog twice, shuffled, plus a duplicate `StopTransaction`. In production, every day: the sum of billed kWh against the sum of charger meter registers | One invoice line per session; difference 0 Wh; 0 duplicates |
| 2 | **Availability of session start** | Chaos test: Session & Billing, Roaming and Operations stopped, and one partner answering with timeouts. Measured from `Authorize` → `StartTransaction` pairs in charger logs | 100% of own customers start; p95 tap-to-lock < 3 s; in production ≥ 99.9% of starts per month |
| 3 | **Scalability** (connections) | 24 hours with 20,000 simulated chargers (heartbeat every 300 s, 15% charging, a meter value every minute), then all 20,000 reconnect within 10 minutes | Gateway CPU < 60%; 0 lost messages; authorisation p95 < 3 s throughout |

### The 3-second budget

Today it takes 11 s because the decision waits for slow systems. On our path there are only the charger, LTE, the gateway and Authorisation. A synchronous call to a partner (p95 ≈ 4 s) would eat the whole budget by itself.

| Path | Card read, firmware | LTE round trip, p95 | Platform | Partner, p95 | Relay and cable lock | Total |
|---|---:|---:|---:|---:|---:|---:|
| Today, p95 | | | | | | 11,000 ms |
| If we asked the partner synchronously | 300 | 800 | | 4,000 | 700 | 5,800 ms |
| **Our path** | 300 | 800 | 150 | | 700 | **1,950 ms** |
| Token in the charger's local list | 300 | | | | 700 | 1,000 ms |

The segments are our estimates, not Voltline measurements; test 2 checks them.

### Who decides when something is down

1. **The charger itself.** The token is in its local list (OCPP `SendLocalList`, `LocalPreAuthorize`): about 1 s, works even without a connection.
2. **Authorisation.** Own customers and the tokens partners pushed in advance over OCPI Tokens. The partner is not asked.
3. **The gateway's snapshot.** If Authorisation does not answer within 800 ms, the gateway decides from a snapshot of tokens in good standing. Authorisation sends it to the gateway every five minutes and the gateway keeps it in memory. About 2.6 s in total.
4. **The partner, live**, only for tokens with whitelist `NEVER`, with a 1 s timeout. No answer means a refusal on the charger screen. Own customers never take this path.

## 2. Containers

A service boundary exists only where there is a different scaling axis or a different failure domain. Five services, each deployed on its own with its own database.

| Container | Runs on | Database | Scales on | Deploys |
|---|---|---|---|---|
| **Charger gateway** | ECS Fargate, 3–4 tasks behind an NLB (TLS) | Gateway DB | Open connections, memory | At most twice a month, with connection draining |
| **Authorisation** | ECS Fargate, 2–3 tasks | Tokens DB | Card taps, a light load | Weekly |
| **Session & Billing** | ECS Fargate, 2 tasks | Billing DB | Finished sessions: ≈ 3 per second at peak in three years | Daily |
| **Roaming** | ECS Fargate, 2 tasks | Roaming DB | Calls to slow partners | Weekly |
| **Operations** | ECS Fargate, 2 tasks | Ops DB | Status events | Any time |
| Kinesis `charger-events` | Managed by AWS | — transport | ≈ 120 messages per second in three years | — |
| Kinesis `domain-events` | Managed by AWS | — transport | Business events, a few per second | — |

### What crosses the trust boundary

- **Chargers:** TLS on the NLB plus a password per charger (OCPP Security Profile 2). The firmware cannot be changed, so client certificates only where the vendor supports them.
- **Partners:** OCPI Credentials tokens in both directions, one per partner.
- **Card PSP:** signed webhooks, an idempotency key on every charge.
- **Driver app and support team:** through the API edge (ALB with WAF).

### Why an NLB and not API Gateway WebSocket

API Gateway closes a WebSocket after two hours and after ten minutes of idleness, so chargers would reconnect all the time. An NLB keeps TCP connections open for long: its default idle timeout is 350 s, and a charger heartbeat every 300 s keeps the connection from timing out.

The vendors' CSV portals are not on the diagram: they are switched off after the parallel run in month five.

## 3. Where the money decision lives

**A session is billed when Session & Billing's database has an invoice line for it. One component, one row.**

Nobody "agrees between themselves". `invoice_lines` has `UNIQUE(session_id)` and is written in one `COMMIT` together with the outbox. The card PSP and Roaming only carry out what is already written. Before that row, delivery is at-least-once with deduplication by a natural key. After it, delivery is at-least-once with an idempotency key.

| Step | Delivery | Where a duplicate dies |
|---|---|---|
| 1. Charger → Gateway | At least once: the charger repeats transaction messages until it gets an answer | Nowhere yet. The gateway answers the charger only after the event is written to the stream, so nothing is lost |
| 2. Kinesis → Billing | At least once, ordered per charger, seven days of replay | — |
| 3. One `COMMIT` | The stream is checkpointed only after the commit | **Here:** the unique key of a reading (charger, transaction, time, measurand, phase) and `UNIQUE(session_id)` |
| 4. Outbox → Roaming | At least once through `domain-events` | Roaming: `UNIQUE(cdr_id)` |
| 5. Outbox → card PSP | At least once | PSP: idempotency key = invoice line id |
| 6. Roaming → partner | At least once, retries for up to an hour | CDR id = session id; corrections only through a credit CDR |

Step 3, all in one transaction:

```sql
-- Session & Billing, one transaction per batch of charger events
BEGIN;
-- a replayed reading dies on the unique key
INSERT INTO meter_readings (charger_id, tx_ref, ts, measurand, phase, wh)
VALUES ($charger, $tx, $ts, $measurand, $phase, $wh)
ON CONFLICT DO NOTHING;

-- a second StopTransaction finds no open session: 0 rows
UPDATE sessions SET stop_ts = $ts, stop_wh = $wh, state = 'ended'
 WHERE charger_id = $charger AND tx_ref = $tx AND state = 'open';

-- price with the tariff version saved at session start; "billed" = this row
INSERT INTO invoice_lines (session_id, kwh, amount_uah)
SELECT s.id, (s.stop_wh - s.start_wh) / 1000.0, price(s.tariff_version, s)
  FROM sessions s
 WHERE s.charger_id = $charger AND s.tx_ref = $tx AND s.state = 'ended'
ON CONFLICT (session_id) DO NOTHING;

-- work for the edges, same transaction
INSERT INTO outbox (key, kind, session_id)
SELECT 'charge-' || s.id, 'charge_card', s.id
  FROM sessions s
 WHERE s.charger_id = $charger AND s.tx_ref = $tx AND s.state = 'ended'
ON CONFLICT (key) DO NOTHING;
COMMIT;  -- only now checkpoint the Kinesis sequence number
```

### Why a duplicate or a gap does not change the bill

- **kWh = stop − start** from the cumulative meter register (`Energy.Active.Import.Register`), not the sum of interval readings.
- **Tariff:** the version saved in the session at start, as the brief requires.
- **Time:** the charger's clock from the message, not the time it arrived.
- **A stop that arrives before its start:** the session is created from the stop and priced once both ends are known.
- **OCPP 1.6:** the server issues `transactionId`. The gateway issues it itself with an insert into its own database under a unique key (charger, connector, start time, `meterStart`), so a `StartTransaction` replayed after an outage gets the same id.
- **OCPP 2.0.1:** the charger generates the id, and `seqNo` catches gaps and duplicates.
- **Who pays:** Billing keeps a copy of "token → contract" from `TokenChanged` events and stores the payer in the session at start.

### When the parties disagree: reconciliation every hour

Billing is right about "billed"; the PSP is right about "money moved".

| Disagreement | What we do |
|---|---|
| Invoice line exists, no PSP charge after 30 minutes | The outbox retries with the same key. A declined card becomes customer debt, not a lost kWh |
| Two charges for one line | The PSP key expired (Stripe, for example, keeps it for 24 hours). Automatic refund of the second, alert |
| A charge exists, no invoice line | Impossible by construction: charges come only from the outbox. Page the on-call engineer, it is a bug |
| A partner rejected a CDR | The line stays. Roaming fixes it and sends a credit CDR, or hands it to a person |
| A partner paid less than the CDR | Roaming opens a dispute. Target: at most 0.1% of sessions reach a person |

## 4. Three moves and their price

| Move | What it buys | Price |
|---|---|---|
| **Connections apart from money.** The Charger gateway holds all 20,000 OCPP connections, translates four vendor dialects and has no business logic | The gateway grows on memory, billing on transactions. Billing is released daily without touching a single connection | One more hop and a stream between the charger and the money, and a release of the gateway itself still reconnects chargers, so we release it at most twice a month |
| **Money in one service.** Session, readings, tariff version, invoice line and outbox share one database | "Billed" is one `COMMIT`, not a saga. The edges are at-least-once plus idempotency keys | Session & Billing is the biggest service, pricing and payment are released together, and splitting them later is impossible without a saga |
| **Authorisation does not wait for partners.** Decisions come from local data: the charger's list, tokens in Authorisation including those pushed over OCPI, the gateway's snapshot. Partners are asked live only for `NEVER` tokens, with a 1 s timeout | The start fits into 3 s even when a partner is down | We decide from a copy that may be minutes old, so a card blocked in that window can charge one session, and that loss is ours or the partner's under the contract |

## 5. The row where we score 1

**Maintainability: five services for four people who are also on call.**

| Characteristic | Score | Why |
|---|---|---|
| Scalability | ●●●●● 5 | The gateway and billing grow on different axes |
| Interoperability | ●●●●○ 4 | A new vendor is an adapter in the gateway; a new partner is configuration in Roaming. Minus: four dialects are tested on a simulator, not on hardware |
| Data integrity | ●●●●○ 4 | One owner of money. Minus: copies of tokens and payers at the edges lag by minutes |
| Availability | ●●●●○ 4 | Starts survive without Billing, Roaming and Operations. Minus: a gateway release reconnects chargers, and all databases share one cluster |
| **Maintainability** | **●○○○○ 1** | Five services, five databases, two streams, a trail across streams instead of a stack trace. Three of the four engineers have not run distributed systems |

"Paying with maintainability" means the system costs more to keep running day to day: not in money, but in the time and attention of four engineers. Five things to build and release instead of one, a bug's trail spread over several services and streams, changes across services that must be released in the right order, more places that can fail at night, and everyone has to understand retries and duplicate events.

### Built in from day one

- Five deployables, not fifteen. A new boundary only for a different scaling axis or failure domain.
- One monorepo, one language and framework (TypeScript and NestJS, as in taxi-app), one CI/CD template and infrastructure as code (AWS CDK) for every service.
- Three managed AWS services for everything: Fargate, Aurora PostgreSQL, Kinesis. No Kafka or Kubernetes to run.
- One trace id `charger_id + tx_ref` in every message, OpenTelemetry → X-Ray: the trail of a session is one query.
- Only two alerts wake anyone up, each with a one-page runbook.

### When it bites

**Trigger:** any of these for two weeks in a row: more than two night calls a week; more than a day a week per engineer spent on infrastructure; a change touching three or more services ships more than once a month.

**Action:** merge Authorisation, Roaming and Operations into one deployable, Core. Their databases and modules stay separate. Three deployables remain: Gateway, Core, Billing, which is service-based.

**What we keep** is what we chose microservices for: connections apart from money, and money in one place. **Price:** Core is released as a whole again.

## Technology stack

AWS, OCPP and OCPI are set by the brief. Everything else is cut to a minimum: one language, one database, one event broker. The language and the database are the same as in taxi-app.

| What | We use | Why |
|---|---|---|
| Services | ECS Fargate; TypeScript and NestJS | Containers without our own servers or Kubernetes; the same language and framework as taxi-app |
| Databases | One Aurora PostgreSQL Multi-AZ cluster with five separate databases | Transactions and unique keys keep "exactly one charge"; one technology instead of two |
| Events | Kinesis Data Streams: `charger-events` and `domain-events` | Order of events per charger, seven days of replay; events are read with the same code everywhere |
| Entry | NLB for chargers; ALB with WAF for the app and partners | The NLB keeps WebSockets open for hours, the ALB routes HTTPS; both are configuration, not servers |
| Infrastructure | AWS CDK, monorepo, one CI/CD template | Infrastructure next to the code, every service released the same way |
| Observability | OpenTelemetry → CloudWatch and X-Ray | One trace id per session, from the charger to the invoice line |
| Protocols | OCPP 1.6-J and 2.0.1; OCPI 2.2.1 | Set by the brief: the chargers and partners speak nothing else |

**What we removed to simplify:**

- **DynamoDB** in the gateway and Operations was replaced by PostgreSQL: 20,000 rows and tens of writes per second are nothing for it.
- **EventBridge** was replaced by a second Kinesis stream: there are only a few business events per second, and one way to read events is simpler than two technologies.
- **Kafka and Kubernetes** were never taken: they are clusters someone has to run.

**Price of simplifying:** one cluster is a shared point of failure for all five services. Aurora Multi-AZ usually fails over in under a minute, and during that time sessions still start from the chargers' local lists and the token snapshot in the gateway's memory. If billing starts slowing authorisation down, its database moves to its own cluster: only the connection string changes in the code.

## Pros and cons

**Pros**

1. Billing can be released every day and the chargers do not notice: the 20,000 connections are held by a separate gateway that is released rarely.
2. Each part grows on its own: more chargers means more gateway tasks; billing (≈ 3 sessions per second) stays small.
3. One failure does not bring down the others: a partner down affects only Roaming; billing down means chargers keep charging and events wait in Kinesis for up to seven days.
4. "Exactly one charge" is an ordinary transaction: all money in one service and one database, no saga.
5. Start in about 1.95 s: partners are not asked at the moment of the tap.
6. A new vendor or partner is a change in one service.
7. A simple stack: Fargate, PostgreSQL and Kinesis, with the same TypeScript and NestJS as taxi-app.

**Cons**

1. Maintainability is the main con: five services, five databases and two streams for four people, three of whom have not run distributed systems.
2. Debugging is harder: a trail across services and streams instead of one stack trace; only the shared trace id helps.
3. A gateway release still drops connections, so the gateway is released at most twice a month.
4. Copies of data lag a little: a card blocked a few minutes ago can pass once.
5. One database cluster is a shared point of failure: about a minute of downtime while Aurora fails over.
6. Billing is a big service that cannot be split later without a saga.

## Attack questions and answers

**"Exactly-once billing across two services — show me."**
We do not bill across two services. A bill is one row in one database of Session & Billing (step 3). Before it: at-least-once delivery and deduplication by a natural key. After it: at-least-once with an idempotency key equal to the invoice line id. Exactly-once here means at-least-once delivery, a receiver that duplicates cannot hurt, and one owner of the money row. Name any duplicate and we show the index where it dies.

**"Four engineers, how many services, and who gets paged at 3 a.m.?"**
Five services, one owner each: A — Charger gateway; B — Session & Billing; C — Authorisation and Roaming; D — Operations and the platform (CI/CD, infrastructure as code, observability). One of the four is on call, a week at a time, and handles both alerts from the runbook whoever owns the service.

| Alert | Condition | Wakes someone? |
|---|---|---|
| **Starts are failing** | Successful starts < 98% over 10 minutes, or authorisation p95 > 3 s | Yes |
| **Money is stuck** | The oldest finished, unpriced session is older than 30 minutes, Kinesis iterator age > 15 minutes, or the billing error queue is not empty | Yes |
| A partner is down | Circuit breaker open, CDRs waiting in the queue | No, a ticket for the morning |
| A charger is silent or faulty | Operations alert | No, it goes to the operations team |

**"20,000 open sockets — what happens when you deploy?"**
A billing release does not touch a single connection, and that is exactly why we split the services. A gateway release goes one task at a time with draining on the NLB, and chargers reconnect with their own backoff, up to 5,000 per step. Charging does not stop when the WebSocket drops: the charger keeps metering and sends its queue later. So a gateway release costs reconnects, not money.

**"Billing is down for an hour — what then?"**
Chargers keep charging, the gateway writes to Kinesis with seven days of retention, nothing is lost. But the "99.9% within an hour" goal is broken for that day: at peak hour that is about 10,000 late sessions. That is why Billing runs two tasks in two availability zones, Aurora is Multi-AZ, and the alert wakes someone after 30 minutes, not after an hour.

**"A partner went down without notice?"**
Own customers do not notice: their tokens are in Authorisation. A partner's tokens with whitelist `ALWAYS` or `ALLOWED` pass from the cache; `NEVER` means a live call with a 1 s timeout, otherwise a refusal. CDRs pile up in Roaming and go out after recovery; we honestly count those sessions as late in the one-hour metric.

**"One database cluster for everyone — that is not microservices any more?"**
Data ownership is set by access rights, not by hardware. Each service has its own database and its own user with no rights on the others, so reading someone else's tables is impossible even by accident. A separate cluster is a change of connection string when there is a reason: load or its own upgrade schedule.

## Load in numbers

There are about 7,000 times more open connections than finished sessions per second. That is why the gateway and billing are different services on different axes: connections press on the gateway's memory, while billing needs only a small Aurora instance even in three years.

| Metric | Today, 2,400 chargers | In three years, 20,000 chargers |
|---|---:|---:|
| Open connections | 2,400 | 20,000 |
| Heartbeats per second (every 300 s) | 8 | 67 |
| Meter values per second (15% charging, every minute) | 6 | 50 |
| Sessions per day (5 per charger) | 12,000 | 100,000 |
| Finished sessions per second at peak hour (10% of the day) | 0.3 | 2.8 |
| Gateway tasks (≈ 5,000 connections per task) | 3 | 4 |
| One charger's backlog after six hours offline | 360 readings | 360 readings |

Assumptions: heartbeat every 300 s, 15% of chargers charging at peak, a meter value every minute, five sessions per charger per day, 10% of sessions in the peak hour. These are our estimates, not Voltline data. At least three gateway tasks, one per availability zone.

## Five-month plan

| Month | What ships |
|---|---|
| 1 | Charger gateway with one vendor (1.6-J), Kinesis, Session & Billing with tariffs. A charger simulator in CI from day one |
| 2 | The other three vendors, including 2.0.1. Authorisation, local lists on chargers, the offline backlog test |
| 3 | Roaming: OCPI Tokens, Sessions, CDRs and Tariffs with the first partner |
| 4 | Operations (map, alerts), hourly reconciliation with the PSP, the 20,000-charger load test |
| 5 | Parallel run with the old CSV billing, comparing every session. Then the switch-over |

## Eight-minute talk

| Time | Topic |
|---|---|
| 0:00 | The choice and the shape: five services, not fifteen, and why the boundaries are here |
| 0:45 | Three characteristics with tests, the 3-second budget |
| 2:00 | The diagram: walk the authorisation path, then the money path |
| 4:00 | The money decision: one row, the SQL, what happens on disagreement |
| 5:30 | Three moves with their price |
| 6:45 | The row with 1: maintainability, the trigger and the action |
| 8:00 | End. Questions: see [attack questions](#attack-questions-and-answers) |

## What the protocols and AWS say

- **OCPP 1.6-J.** The charger queues transaction messages (`StartTransaction`, `MeterValues` with a `transactionId`, `StopTransaction`) while offline and retries them: `TransactionMessageAttempts`, `TransactionMessageRetryInterval`. The server issues `transactionId`. Offline authorisation: the local list (`SendLocalList`), the cache, `LocalAuthorizeOffline`, `LocalPreAuthorize`.
- **OCPP 2.0.1.** `TransactionEvent` (Started, Updated, Ended) with a `transactionId` from the charger, a `seqNo` counter and an `offline` flag.
- **OCPI 2.2.1.** Voltline is both a CPO (its own chargers) and an eMSP (its own customers abroad). Tokens: the eMSP pushes tokens to the CPO in advance with whitelist `ALWAYS`, `ALLOWED`, `ALLOWED_OFFLINE` or `NEVER`; real-time authorisation only when needed. The CPO pushes CDRs, and they cannot be changed: corrections only through a credit CDR.
- **AWS.** API Gateway WebSocket: at most two hours per connection and ten minutes of idleness. An NLB keeps TCP open for long, with a default idle timeout of 350 s.

Specifications: [Open Charge Alliance (OCPP)](https://openchargealliance.org/), [OCPI on GitHub](https://github.com/ocpi/ocpi), [API Gateway quotas](https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html).

## Same patterns as in taxi-app

- Outbox and idempotency keys for the offline queue — [ADR-0006](../../architecture/adr/0006-idempotent-actions-offline-queue-and-outbox.md).
- Money in one service: the trip service holds payment together with the trip — [ADR-0010](../../architecture/adr/0010-ideal-trip-and-dispatch-services.md).
- Connections apart from logic: the real-time edge knows no business rules — [ADR-0009](../../architecture/adr/0009-keep-backend-unsplit-dispatch-first-seam.md) and [ADR-0010](../../architecture/adr/0010-ideal-trip-and-dispatch-services.md).
- The rows "what it fails" and "revisit when" — as in [ADR-0008](../../architecture/adr/0008-modular-monolith-shape.md).
