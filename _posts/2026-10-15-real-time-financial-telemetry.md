---
layout: post
title: "Building Real-Time Financial Telemetry at Scale: An Architecture That Doesn't Interfere with Payments"
date: 2026-10-15
description: "An architecture for real-time financial telemetry at scale that adds no dependencies to payment processing paths."
tags: [telemetry, real-time-analytics, financial-services, apache-kafka, apache-flink, apache-druid, risingwave, distributed-systems, financial]
---
![Real-time Financial Telemetry]({{ '/assets/real-time-telemetry-banner.jpg' | relative_url }})

A few years ago, while consulting for a financial services client, I ran into a
problem that comes up fairly often in large distributed systems: how do you get
a reasonably accurate, real-time picture of what's happening across a platform
without introducing additional dependencies into its critical processing paths?

More recently, I faced a conceptually similar problem in AdTech. The business
requirements were different, but the underlying engineering challenges had a lot
in common: high event volumes, asynchronous processing, aggregation across
multiple dimensions, and the need to make information available quickly without
interfering with the systems generating it.

I started thinking about whether there is a common architectural approach that
works well for both cases.

Rather than describe a particular client's implementation, I'll use a
hypothetical payment platform as an example. It provides a convenient way to
discuss transaction lifecycles, authorization and settlement events, and
monetary aggregation. The same ideas can be applied to other event-driven
systems, including AdTech.

Consider a hypothetical payment platform with tens of thousands of merchant
accounts, multiple processing regions, and an asynchronous transaction
lifecycle. The requirements might include requests per second, bandwidth,
completed settlements, authorized dollar volume, and cleared dollar volume, all
updated once a second.

For a relatively small deployment, this is straightforward. A few application
counters, Prometheus, and Grafana will get you quite far.

Things become more interesting as the platform grows. With 10,000–100,000 active
accounts, the problem is no longer simply collecting metrics. We need to
maintain aggregation state across multiple dimensions, correlate events that may
arrive hours apart, and make sure that the monitoring infrastructure remains
independent of the payment processing path.

Rather than discussing a solution tied to a specific implementation, I'd like to
explore an architecture that addresses these requirements and can be adapted to
other event-driven systems, including AdTech platforms.

The example uses Vector, Apache Kafka, RisingWave, and Grafana. ClickHouse or
Apache Druid can be added for historical analytics and heavier reporting
workloads.

## 1. Keep Telemetry Out of the Payment Path

One decision I'd make early is whether telemetry loss is acceptable during
collector failures.

For most operational dashboards, losing a small number of events is preferable
to slowing down payment processing. If the events are needed for financial
reconciliation, however, they should not rely on this best-effort telemetry path
in the first place.

That distinction is important. Operational telemetry and authoritative business
records may describe the same activity, but they have different delivery
guarantees. A payment request should not wait for a metrics backend, a message
broker, or a stream processor. If the analytics system is unavailable, the
payment system should continue to do its job.

One way to achieve this is to emit a compact event to a local collection
interface and let a separate agent handle delivery. On Linux, a Unix domain
socket can be a useful option. It avoids a network hop and can provide a simple
local boundary between the application and the collector.

That does not make the send operation magically non-blocking or failure-proof.
The application still needs a bounded local queue or a carefully chosen socket
strategy, a defined behavior when buffers fill, and a policy for events that
cannot be delivered. The important point is that the application should not
synchronously wait for remote infrastructure.

![Multi-Region Real-Time Telemetry
Architecture]({{ '/assets/real-time-telemetry.jpg' | relative_url }})

The local agent is responsible for batching, compression, retrying, and
forwarding. It should have bounded buffers and explicit limits. An unbounded
queue merely converts a downstream outage into eventual memory exhaustion.

There is also an important operational question: what happens if the local
collector is down? Depending on how critical the telemetry is, the application
can drop events, write to a small local spool, or increment a separate
dropped-event counter. Each choice has a cost. A local spool improves
recoverability but adds disk management and can introduce backpressure if it
fills. Dropping is simpler, but it means dashboards are approximate during the
failure.

For operational telemetry, a deliberate and observable loss policy is often
preferable to putting the payment path at risk.

## 2. Define an Event Contract Before Choosing the Pipeline

The event schema is the foundation of the system. It should be compact,
versioned, and explicit about units and semantics.

For example:
```json
{
  "schema_vsn":     1,
  "event_id":       "01J8Z6R7M6Y3F6N2WQ8A2D4K9P",
  "event_type":     "payment.authorized",
  "event_time":     "2026-12-14T18:42:11.381Z",
  "region":         "us-east-1",
  "merchant_id":    "merchant-123",
  "transaction_id": "txn-987",
  "amount_minor":   12500,
  "currency":       "USD",
  "attributes": {
    "channel":        "web",
    "payment_method": "card"
  }
}
```
A few details are worth calling out:

- **Use a stable event identifier.** It gives downstream consumers a way to
  detect duplicate delivery.
- **Carry both transaction and merchant identifiers.** They serve different
  purposes: transaction identifiers help correlate a lifecycle, while merchant
  identifiers support account-level reporting.
- **Represent money as integer minor units.** For currencies with two decimal
  places, 12,500 represents 125.00. The currency is still required because not
  every currency uses two decimal places.
- **Distinguish event time from ingestion time.** Event time describes when the
  business event occurred; ingestion time describes when the pipeline received
  it. Both are useful when diagnosing delays and handling late arrivals.
- **Version the schema.** Additive changes are easier to manage than silently
  changing the meaning or type of an existing field.

The example is intentionally small. In a real system, the event contract would
also define the meaning of each lifecycle event, the source that is
authoritative for it, and whether corrections or reversals are represented as
new events.

It is tempting to put every useful attribute into every event. That can make
downstream queries convenient, but it also increases payload size and creates
coupling between producers and consumers. A good compromise is to include
identifiers and dimensions that are stable and necessary for aggregation, while
keeping optional or slowly changing enrichment separate.

## 3. Use Kafka as the Regional Ingestion Boundary

Kafka provides a durable, replayable event log between collection and stream
processing. It also lets the ingestion layer scale independently from the
consumers.

A common deployment pattern is to run Kafka in each processing region and keep
the first stage of ingestion local. This avoids sending every event across
regions before it has been accepted into a durable log. Cross-region replication
can be added for disaster recovery, centralized analytics, or global views,
depending on the recovery objectives and data residency requirements.

Partitioning deserves more thought than simply choosing `merchant_id` because
reports are merchant-oriented.

For this particular architecture, I'd start with `transaction_id` as the
partition key because transaction lifecycle correlation is one of the more
demanding operations. Merchant-level aggregation can be performed downstream.

This does mean that merchant-level queries require aggregation across
partitions, but that is generally a more manageable trade-off than splitting the
lifecycle of a transaction across multiple partitions and having to reconstruct
it later.

I'd revisit this decision if the traffic distribution showed significant
transaction-key skew or if merchant-local processing became the dominant
workload.

If the main workload is account-local aggregation and transaction correlation is
handled elsewhere, partitioning by merchant may be appropriate. There is no
universally correct key: the choice depends on the dominant stateful operation,
event distribution, and expected skew.

Avoid adding a random salt to an account key just to spread load unless the
downstream design explicitly accounts for it. Salting distributes a hot key
across partitions, but it also splits that account's state. The results must
then be merged, and joins that assume all related events share a partition may
stop working as intended.

The number of partitions should be selected based on measured throughput,
consumer parallelism, recovery time, and key distribution—not simply the number
of merchant accounts. A few very active merchants can matter more than thousands
of quiet ones.

Kafka retention should reflect the replay and recovery strategy. Retaining a few
hours may be sufficient for a fast operational pipeline, while a longer
retention period can make it easier to rebuild derived state after a bug or
schema change. Long-term archival is often better handled by a separate
object-storage sink rather than treating Kafka as the permanent system of
record.

## 4. Use a Stream Processor for Incremental Aggregation and Correlation

Once events are in Kafka, we need a stream processor capable of maintaining
incremental aggregations and correlating events over time.

There are several ways to approach this, including Apache Flink and RisingWave.
For an architecture centered around continuous SQL queries and materialized
views, I'd consider RisingWave first. Flink is also a strong option,
particularly when processing logic requires more control or custom stateful
operators.

The choice should ultimately be validated against the actual workload:
throughput, state size, event-time semantics, recovery behavior, and operational
complexity. I wouldn't choose a streaming engine based on benchmark numbers
alone.

The attraction of this model is that consumers do not need to repeatedly scan
all historical events to answer simple operational questions. The processor
maintains state as events arrive and exposes the results through SQL.

For example, a one-second aggregation by merchant and event type might look
conceptually like this:
```sql
CREATE MATERIALIZED VIEW merchant_event_rates AS
SELECT
    merchant_id,
    event_type,
    window_start,
    COUNT(*) AS event_count
FROM TUMBLE(
    payment_events,
    event_time,
    INTERVAL '1' SECOND
)
GROUP BY
    merchant_id,
    event_type,
    window_start;
```
This is illustrative SQL. Exact window-function syntax, source definitions,
timestamp handling, and supported features should be checked against the
deployed RisingWave version.

A view like this can support dashboards showing request rates, authorization
rates, declines, and other event counts. Similar views can aggregate bytes or
amounts, provided that the units and currency semantics are explicit.

### Correlating Events Across a Transaction Lifecycle

The more interesting problem is often not counting events, but correlating
events that may be separated by a substantial amount of time.

For example, an authorization may occur now while its settlement event arrives
hours later. A dashboard may need to show both authorized volume and cleared
volume, as well as the difference between them.

A stream processor can maintain keyed state and join related event streams. A
conceptual SQL pattern is:
```sql
SELECT
    a.merchant_id,
    a.transaction_id,
    a.amount_minor AS authorized_minor,
    s.amount_minor AS settled_minor,
    s.event_time   AS settled_at
FROM authorizations AS a
JOIN settlements    AS s
  ON a.transaction_id = s.transaction_id
 AND s.event_time    >= a.event_time
 AND s.event_time    <= a.event_time + INTERVAL '24' HOUR;
```
This illustrates the business relationship, not a complete production query. In
an actual implementation, the join's time semantics, state retention, late-event
behavior, and handling of multiple matching events must be defined explicitly.
Depending on the engine, the syntax and supported join pattern may differ.

A 24-hour correlation horizon is a business assumption, not a universal
technical constant. If settlement can happen later, the horizon must reflect
that. If a transaction can be captured in multiple parts, refunded, reversed, or
corrected, a single authorization-to-settlement join is not enough. Those are
separate lifecycle events with their own semantics.

### Replicating Raw Kafka Events vs. Materialized Views

When operating regional clusters, cross-region communication typically comes
down to two choices, or a hybrid of both:

- **Replicating raw Kafka events** preserves full event fidelity and enables
  cross-region lifecycle correlation (such as an authorization in one region
  settling in another) at the cost of higher WAN bandwidth and duplicated state.
- **Replicating or querying materialized view rollups** saves substantial WAN
  bandwidth and avoids cross-region join overhead for global metrics, though
  pre-aggregated rollups cannot be joined as raw events after aggregation.

A hybrid approach—replicating compact rollups for global operational visibility
while selectively replicating raw lifecycle events where cross-region
correlation is required—often balances cost and capability cleanly.

### Late and Duplicate Events

Distributed systems deliver events late and sometimes more than once. A reliable
design should assume both.

Deduplication can use `event_id`, but the deduplication window has to be chosen
carefully. If the retention period is too short, a delayed retry can be counted
twice. If it is too long, state grows unnecessarily. The correct value depends
on producer retry behavior, broker retention, and the maximum delay the system
is expected to tolerate.

Event-time watermarks can help a stream processor decide when a window is
sufficiently complete to emit a result. A watermark is not simply a timer that
deletes all state after a fixed interval. Its behavior depends on the source's
progress, partition activity, configured lateness, and the engine's semantics.
Idle partitions and unusually delayed events need attention.

For financial-style metrics, it is often useful to distinguish a fast
provisional view from a reconciled view. The first is optimized for low latency
and may be revised as late events arrive. The second is based on a more complete
event history and is used for reporting or reconciliation. A dashboard should
make that distinction visible rather than presenting every number as final.

## 5. Add an Analytical Store When the Query Workload Requires It

A streaming database is useful for continuously maintained operational views,
but it may not be the right place for every historical or exploratory query.

If users need to inspect months of activity, run ad hoc breakdowns, or support
many concurrent analytical queries, a columnar analytical database can
complement the streaming layer.

Two common options are:

- **ClickHouse** is a column-oriented database designed for high-performance
  analytical queries over large datasets.
- **Apache Druid** is designed for real-time and historical analytics, with a
  strong focus on time-oriented event data and interactive exploration.

I wouldn't introduce ClickHouse or Druid into the initial deployment unless
there is a concrete requirement for historical analytics or more complex ad hoc
queries.

The streaming database should handle the continuously maintained operational
views. An analytical database becomes useful when users start asking questions
that go beyond those views: historical comparisons, arbitrary breakdowns, long
retention periods, or queries across large event populations.

At that point, ClickHouse would be one of my first candidates. Druid is also
worth considering, particularly for time-oriented analytical workloads.

The important thing is not to introduce another stateful system before the
workload justifies it.

## 6. Keep Prometheus Focused on Service Health

Prometheus and Grafana remain useful in this architecture. The point is not to
replace them, but to avoid using a metrics system as a general-purpose event
warehouse.

Prometheus is a good fit for infrastructure and service-level metrics such as:

- Request latency histograms
- Error rates
- Queue depth
- CPU and memory utilization
- Kafka consumer lag
- Collector buffer utilization
- Stream-processing checkpoint and state metrics

The challenge comes when labels contain unbounded or very high-cardinality
identifiers, such as transaction IDs or large populations of merchant IDs. Every
distinct label combination creates another time series, which increases memory
use, storage, and query cost.

This does not mean that every per-merchant metric is automatically wrong. A
bounded set of merchants or carefully controlled dimensions may be perfectly
reasonable. The decision should be based on cardinality estimates and the
operational cost of the resulting series.

For high-cardinality business analytics, query the streaming or analytical store
instead. Grafana can visualize data from multiple sources, so the dashboards do
not need to force every data type into Prometheus.

There is also a precision consideration. Prometheus samples are represented as
floating-point values. That is usually fine for rates, latency, and operational
trends, but it is not an ideal representation for exact financial arithmetic
over large values. Keep exact monetary amounts in integer or decimal
representations in the event and analytical layers, and use Prometheus for
operational measurements rather than ledger-grade totals.

## 7. Production Details That Are Easy to Underestimate

The architecture is relatively straightforward on a whiteboard. Most of the
difficult work appears when the system is operated under real traffic and
failure conditions.

### Backpressure and Bounded Buffers

Every queue needs a limit and a policy for what happens when it fills. This
applies to the application-to-agent boundary, the agent's internal buffers,
Kafka producers, and stream-processing consumers.

Monitor queue occupancy and dropped-event counts. If the telemetry pipeline
starts falling behind, operators should be able to tell whether the bottleneck
is local collection, network delivery, Kafka ingestion, or downstream
processing.

### Regional Failures and Recovery

Decide what a region is expected to do when it loses connectivity to another
region. Local ingestion may continue while global dashboards become stale. That
can be an acceptable degraded mode, but it should be explicit.

Test recovery rather than assuming replication solves every problem. Measure how
long it takes to restore consumer progress, rebuild materialized state, and make
dashboards current again.

### State Growth

Stateful joins and deduplication can consume substantial memory and storage. A
theoretical upper bound—such as the number of transactions multiplied by a
maximum correlation interval—can help with capacity planning, but it should not
be mistaken for normal occupancy.

Measure actual state size under realistic traffic, including the distribution of
transaction lifetimes and the effect of late events. Put limits around the state
the system is expected to retain, and make the behavior at those limits
explicit.

### Corrections, Reversals, and Partial Settlement

Real transaction lifecycles are rarely a neat pair of one authorization and one
settlement. There may be multiple captures, partial refunds, reversals,
chargebacks, and corrections.

Model these as explicit events. Avoid treating every new event as a replacement
for the previous one unless that is the defined business rule. Derived totals
should be reproducible from the event history, and corrections should have a
clear effect on prior aggregates.

### Currency and Foreign Exchange

Never aggregate raw minor-unit amounts across currencies as if they were
directly comparable. If a global total is needed, define the conversion policy:
which rate source is used, whether the rate is based on event time or settlement
time, how rate revisions are handled, and how rounding works.

A currency conversion is a business rule as much as a technical join.

### Observability of the Telemetry Pipeline

The telemetry pipeline needs its own monitoring. At minimum, track:

- Events produced and accepted by the local collector
- Events dropped at each boundary
- Producer retry rates and delivery errors
- Kafka partition throughput and consumer lag
- Stream-processing input/output rates
- Checkpoint duration and failures
- State size and retention behavior
- End-to-end event freshness

A dashboard that displays stale numbers without showing their freshness can be
worse than no dashboard at all.

### Replay and Reproducibility

Keep enough raw data to investigate discrepancies and rebuild derived views. A
replay mechanism is especially important when a bug in an aggregation query is
discovered after deployment.

Replay should be tested with the same schema versions, event-time rules, and
deduplication behavior used in production. Otherwise, a rebuilt view may not
match the original result.

## 8. How I'd Validate the Architecture

Before committing to a particular technology stack, I'd build a small prototype
around a representative workload.

I'd pay particular attention to a few things:

- **Event distribution:** Generate realistic traffic, including a small number
  of accounts producing a disproportionate share of events.
- **Correlation windows:** Simulate transactions whose lifecycle events arrive
  minutes or hours apart.
- **Duplicate and delayed delivery:** Introduce retries, out-of-order events,
  and delayed settlements.
- **Regional failures:** Disconnect consumers or regional links and observe how
  the system recovers.
- **State growth:** Measure how much state accumulates during normal operation
  and during periods of delayed event delivery.
- **End-to-end latency:** Measure the time between event generation and its
  appearance in an operational query.

I'd also test recovery by rebuilding materialized views from retained events. A
system that performs well during normal operation but takes hours to recover
after a failure may not be particularly useful in practice.

These tests would help determine not just whether the architecture works, but
where its actual scaling limits are.

## 9. A Common Approach to Real-Time Telemetry

The payment platform in this article is just an example. The underlying problem
is much broader.

I've encountered conceptually similar requirements in financial services and
AdTech, and I suspect many other distributed systems eventually run into the
same challenge: getting a timely, consistent picture of system activity without
making the monitoring and analytics infrastructure part of the critical
processing path.

My preference would be to keep the architecture relatively simple:

- Emit compact events from the application.
- Decouple collection and delivery using a local agent.
- Use Kafka as the durable ingestion and replay boundary.
- Maintain incremental aggregations and event correlations in a streaming
  engine.
- Use Grafana for operational visibility.
- Add an analytical database when the query workload justifies it.

The interesting part isn't necessarily which streaming database or message
broker we choose. It's how we separate event generation from event processing,
and how we make sure the analytics infrastructure cannot interfere with the
systems it observes.

I'd start small, validate the design under realistic conditions, and add
complexity only when measurements demonstrate the need for it.

That is the common approach I'd consider for any distributed platform where
real-time visibility needs to scale alongside the business itself.