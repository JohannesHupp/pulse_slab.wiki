# Telemetry Example

The `pulse_slab_flutter` repository contains a small, independently runnable
Flutter telemetry application. It is a focused load-test and observability tool
for the data plane, not a production dashboard template.

Its purpose is to make one behavior visible:

> The application can process many input updates while Flutter receives only
> the latest relevant state at a useful UI cadence.

## Run the application

From the repository root:

```powershell
cd packages/pulse_slab_flutter/example
flutter run --profile
```

`--profile` is recommended for meaningful frame and CPU observations. Debug
mode adds instrumentation and can substantially change the apparent throughput.

The application runs on the Flutter platforms supported by the local toolchain.
It has no chart package or other example-only package dependency beyond the
standard Flutter dependencies declared in its example `pubspec.yaml`.

## What the simulation does

The dashboard allocates 24 fixed-layout telemetry records. Each simulated input
selects a sensor and writes these fields in a core transaction:

| Field         | Type           | Meaning                                      |
| ------------- | -------------- | -------------------------------------------- |
| `timestamp`   | `Float64Field` | Simulation time in seconds.                  |
| `temperature` | `Float32Field` | A changing sensor value.                     |
| `pressure`    | `Float32Field` | A second changing scalar value.              |
| `status`      | `Uint16Field`  | Bit flags derived from the generated values. |

The source runs from a periodic timer with a nominal 16-millisecond tick. It
uses actual elapsed time rather than assuming that every tick arrived on time,
then calculates how many updates the selected target rate requires. All updates
for a tick are grouped in one `PulseStore.transaction` call.

```mermaid
flowchart LR
  Timer[Periodic simulation tick] --> Count[Calculate requested updates]
  Count --> Cap{Within per-tick cap?}
  Cap -->|Yes| Write[Write simulated values]
  Cap -->|No| Drop[Count excess as simulation drops]
  Write --> Transaction[One core transaction]
  Transaction --> Records[24 compact telemetry records]
  Records --> Adapter[Frame-coalesced Flutter listeners]
  Adapter --> Metrics[Dashboard metrics and cards]
```

Within a single tick, the same sensor can be updated more than once. The store
still processes each generated update, but its transaction semantics merge the
net final field changes per record before committing. This is appropriate for a
replaceable current-state display. It is not a lossless history of every
generated sample.

## Load controls

The control card contains **Start**, **Pause**, and **Reset** actions, a slider,
and five quick load levels:

| Preset     | Target rate                  |
| ---------- | ---------------------------- |
| `10k / s`  | 10,000 updates per second    |
| `25k / s`  | 25,000 updates per second    |
| `100k / s` | 100,000 updates per second   |
| `500k / s` | 500,000 updates per second   |
| `1M / s`   | 1,000,000 updates per second |

The slider range is 200 to 1,000,000 updates per second. The current source
implementation deliberately limits one timer tick to 32,768 simulated updates.
If a delayed tick requests more work, the excess is reported as a **simulation
drop** and the remainder is reset. This is a responsiveness guard for the
example, not an internal `PulseStore` data loss policy.

At a nominal 16-millisecond cadence, a 1,000,000-per-second target requests
about 16,000 updates per tick, below the cap. Device speed, frame scheduling,
debug mode, and other application work still determine the rate that can be
observed in practice.

## Dashboard metrics

The dashboard refreshes its displayed metrics approximately every 250
milliseconds. Interpret its counters as follows:

| Metric              | Definition                                                                  | What it indicates                                                               |
| ------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Input rate          | Recent processed-update count divided by actual elapsed time.               | Effective source-processing rate, not merely the configured target.             |
| Processed updates   | Total simulated updates admitted to a tick transaction.                     | How much input work reached the data plane.                                     |
| UI deliveries       | Notifications observed from the 24 frame-coalesced telemetry listenables.   | UI-facing state deliveries, which should often be lower than processed updates. |
| UI coalesced        | Accepted listener changes merged into already-pending UI notifications.     | Useful state updates that were intentionally collapsed before UI delivery.      |
| Widget rebuilds     | Builds observed from the visible field-filtered record cards.               | Rebuild work for those cards, not a count of every framework build in the app.  |
| Journal utilization | Occupancy of the bounded core change journal at the sampling boundary.      | Whether the sampled state-monitoring journal is approaching capacity.           |
| Journal overwrites  | Cumulative oldest-entry replacements under the journal's configured policy. | Evidence that journal consumers or capacity should be reviewed.                 |
| Simulation drops    | Requested source inputs above the 32,768 per-tick example cap.              | Example workload saturation, not a hidden store queue.                          |

The dashboard reads and clears its change journal after sampling it. That
intentional design makes the journal a replaceable-state monitor for the
example. It must not be copied into an application that requires acknowledged,
lossless domain events.

## Field-filtered views

The visible cards demonstrate two selection patterns:

- **Sensor 0** subscribes to `temperature` only.
- **Sensors 1 through 8** subscribe to `temperature | status`.

A pressure-only state change does not match either card's selected mask, so it
does not cause those cards to rebuild. Each card reads the latest committed
record state when its selected fields are delivered to the Flutter UI.

The application also owns a `ReactiveRecordListenable` for each sensor to
measure total UI deliveries and coalescing. Those monitor listenables are
separate from the card widgets, which is why the UI-delivery counter and the
widget-rebuild counter measure different things.

## Chart implementation

The temperature history uses a fixed-capacity `Float32List` ring buffer with
180 entries. A `CustomPainter` renders it directly. This keeps the example from
introducing a large chart dependency or allocating a new object history for
every telemetry value.

The chart is intentionally a compact representation of Sensor 0's recent
temperature values. It does not claim to retain every intermediate source
sample under a high rate.

## How to investigate load behavior

1. Run in profile mode and start at `10k / s`.
2. Compare **Processed updates** with **UI deliveries** and **UI coalesced**.
   A substantial gap can be healthy: it demonstrates that the UI is receiving
   replaceable state rather than an input-frequency notification stream.
3. Raise the rate through `100k / s`, `500k / s`, and `1M / s`.
4. Watch **Widget rebuilds**. Field filtering and frame delivery should prevent
   unrelated record fields from triggering visible-card rebuilds.
5. Watch **Simulation drops**. A nonzero count means a timer tick exceeded the
   example's explicit per-tick work limit; reduce rate or inspect the device
   and workload before interpreting it as a store failure.
6. Watch **Journal utilization** and **Journal overwrites**. Increase journal
   capacity or change monitoring strategy if the application needs to retain
   more state observations between drains.
7. Open Flutter DevTools in profile mode to inspect CPU samples, frame time,
   rebuilds, and allocations alongside these application-level counters.

Do not treat a single machine's rate as a package benchmark. The application
includes random value generation, math, transaction work, metrics, chart
painting, and widget work. Use the repeatable core benchmark suite for a more
isolated regression signal.

## Reset behavior

**Reset** disposes the delivery meter and store, recreates the records and
subscriptions, clears the fixed history buffer, and resets all local metrics.
If the source was running, it resumes after reset. This makes record and
subscription ownership explicit while keeping the test application reusable.

## Related pages

- [[Flutter Integration]] explains `ReactiveRecordBuilder` and
  `ReactiveRecordListenable`.
- [[Transactions and Delivery]] explains core transactions, field masks, and
  journal policies.
- [[Performance and Benchmarking]] covers profiling and the core benchmark
  program.
