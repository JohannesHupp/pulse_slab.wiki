# Pulse Slab Wiki

Welcome to the technical documentation for **Pulse Slab**, a high-throughput
reactive data plane for Dart and Flutter.

Pulse Slab is designed for applications that receive many scalar updates but
must not rebuild, allocate, or notify at the same rate as their input source.
Its central rule is:

> Process every important input, but deliver only the state changes that each
> consumer can use.

The project is split into two independently publishable packages:

| Package                                                             | Use it when you need                                                                 | Runtime dependency       |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------ |
| [`pulse_slab`](https://pub.dev/packages/pulse_slab)                 | Typed-memory records, transactions, journals, subscriptions, and byte-batch workers. | Dart SDK only            |
| [`pulse_slab_flutter`](https://pub.dev/packages/pulse_slab_flutter) | Frame-coalesced Flutter listenables and field-filtered widgets.                      | Flutter and `pulse_slab` |

Flutter applications normally depend on `pulse_slab_flutter`; it re-exports
the core API. Services, command-line tools, and worker-side code should depend
on `pulse_slab` directly.

## What Pulse Slab is for

Pulse Slab is a good fit when state consists primarily of fixed-layout scalar
records and updates arrive continuously:

- Telemetry, dashboards, monitoring, industrial controls, simulations, and
  games.
- Large groups of entities with numeric fields, flags, timestamps, and small
  fixed-width byte values.
- Producer rates higher than a UI or downstream observer can meaningfully use.
- Applications that need explicit bounds on queues, memory, and notification
  work.

It is deliberately not a general replacement for application architecture,
dependency injection, navigation, arbitrary object graphs, or a lossless event
bus. See [[Core Concepts]] for the distinction between replaceable state and
lossless domain events.

## Architecture at a glance

```mermaid
flowchart LR
  Source[Input source] --> Normalize[Decode and normalize]
  Normalize --> Transaction[Core transaction]
  Transaction --> Memory[Typed-memory segments]
  Transaction --> Journal[Bounded change journal]
  Transaction --> Subscriptions[Field-filtered subscriptions]
  Subscriptions --> Services[Core consumers]
  Subscriptions --> Adapter[Flutter frame coalescer]
  Adapter --> Widgets[Relevant widgets only]
```

The core owns state and commits it synchronously. The optional Flutter adapter
does not own another copy of the store; it observes committed changes and
coalesces UI notifications to the configured cadence.

## Start here

1. Choose the correct package in [[Package Boundaries and Installation]].
2. Read [[Getting Started]] and build a small record layout.
3. Learn the lifecycle and safety model in [[Core Concepts]].
4. Choose layouts, field types, byte order, and masks in
   [[Layouts and Typed Memory]].
5. Learn transactional writes, subscriptions, journals, and delivery policies
   in [[Transactions and Delivery]].
6. For a Flutter UI, continue with [[Flutter Integration]].

## Documentation map

| Page                                    | Audience              | Contents                                                                          |
| --------------------------------------- | --------------------- | --------------------------------------------------------------------------------- |
| [[Package Boundaries and Installation]] | All users             | Core versus Flutter package selection, imports, workspace use, and compatibility. |
| [[Getting Started]]                     | All users             | Installation and a complete first record flow.                                    |
| [[Core Concepts]]                       | All users             | Ownership, handles, records, versions, and lifecycle.                             |
| [[Layouts and Typed Memory]]            | Core users            | Field types, alignment, endianness, byte fields, and web limits.                  |
| [[Transactions and Delivery]]           | Core users            | Commit rules, dirty masks, journals, subscriptions, and reentrancy.               |
| [[Flutter Integration]]                 | Flutter users         | Builders, listenables, frame delivery, testing, and the telemetry example.        |
| [[Telemetry Example]]                   | Flutter users         | High-rate simulation controls, dashboard metrics, and profiling guidance.         |
| [[Workers and Isolates]]                | Systems users         | Byte-batch worker ownership, backpressure, shutdown, and errors.                  |
| [[Performance and Benchmarking]]        | Performance engineers | Measurement model, counters, benchmarks, and profiling.                           |
| [[API Reference]]                       | API users             | Public type map, import paths, exceptions, and generated API references.          |
| [[Maintainer Guide]]                    | Maintainers           | Workspace, CI, releases, GitHub Releases, and pub.dev publishing.                 |
| [[Troubleshooting and FAQ]]             | All users             | Common errors, operational symptoms, and recovery guidance.                       |
| [[Contributing and Roadmap]]            | Contributors          | Design constraints, contribution guidance, and planned work.                      |

## Important boundaries

- A store is owned by one isolate and has one writer at a time.
- Ordinary Dart heap memory and `Uint8List` values are not shared mutable
  memory between isolates.
- The change journal and delivery policies represent replaceable state. They do
  not guarantee lossless domain-event delivery.
- A record layout supports at most 31 independently tracked fields so dirty
  masks remain exact on Dart VM and JavaScript targets.
- Fixed-byte zero-copy views are read-only aliases and remain valid only while
  their record is live.

For architectural rationale and trade-offs, start with [[Core Concepts]] and
[[Performance and Benchmarking]].
