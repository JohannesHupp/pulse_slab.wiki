# Contributing and Roadmap

Pulse Slab welcomes focused contributions that preserve its core contract:
process important state inputs, then deliver only the selected current state
that a consumer can use. The project values measurable behavior, explicit
ownership, bounded work, and clear API evolution over feature count.

## Contribution workflow

Use the repository branch model for all normal changes:

```text
feature/<short-description> -> integration -> main
```

1. Create a focused `feature/` branch from `integration`.
2. Keep a change scoped to one observable problem or improvement.
3. Add or update deterministic tests before relying on benchmark output.
4. Run formatting, analysis, core tests, Flutter tests where applicable, and
   publication dry runs for package metadata changes.
5. Update public Dart documentation, package README content, and relevant Wiki
   pages with any behavior or contract change.
6. Open a pull request to `integration`. Release-ready changes proceed from
   `integration` to protected `main`.

Do not commit generated `publish/` output, coverage files, local benchmark
results, IDE state, or a package archive. Those artifacts are intentionally
recreated by tooling and CI.

## What a good change includes

| Change type                    | Expected evidence                                                                           |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| Public API change              | DartDoc, compatibility note, unit tests, and a migration explanation when behavior changes. |
| Typed-memory/layout change     | Scalar-type, alignment, bounds, byte-order, and web-portability coverage where relevant.    |
| Transaction or delivery change | Commit, rollback, version, dirty-mask, reentrancy, and bounded-queue tests.                 |
| Flutter adapter change         | Widget tests proving selected fields rebuild and unrelated fields do not.                   |
| Worker or isolate change       | Ownership, backpressure, startup, shutdown, and error-propagation tests.                    |
| Performance change             | A representative benchmark delta plus an explanation of allocation and latency trade-offs.  |
| Release/configuration change   | Workflow validation, dry-run publication review, and maintainer documentation update.       |

Avoid adding dependencies to the core package merely for convenience. A core
dependency must be justified by the data-plane contract and its steady-state
allocation, deployment, and platform effects.

## Design guardrails

Changes should preserve the following properties unless a versioned design
decision explicitly replaces them:

- The core package remains Dart-only and usable without Flutter bindings.
- A `PulseStore` is owned by one isolate and has one writer at a time.
- Fixed-layout numeric state stays in typed data rather than general
  `List<int>` or `List<double>` bulk storage.
- Field descriptors retain resolved offsets; hot paths do not use string
  lookups or reflection.
- Record handles remain stable identifiers with generation-based stale-handle
  detection rather than raw memory addresses.
- Transactions commit synchronously and expose no partially written bytes to
  ordinary readers or subscriptions.
- Change journals and deferred delivery queues remain bounded.
- Field masks and per-record subscription buckets avoid global listener scans.
- Flutter bindings do not force a widget rebuild for every input update.
- State coalescing is never presented as lossless event delivery.
- Worker APIs remain honest about byte transfer, isolate ownership, and
  shutdown; they do not claim ordinary Dart heap sharing.

If a proposal violates a guardrail, document the new ownership, ordering,
backpressure, failure, performance, and migration semantics before beginning
implementation.

## Documentation source of truth

The package READMEs and Dart API documentation are the primary end-user
installation and public-surface references. Repository `docs/` files retain
detailed design and release procedures. This Wiki is a navigable operational
and conceptual guide.

When behavior changes, update the closest source documentation and its Wiki
counterpart in the same pull request. For example:

| Source document        | Wiki counterpart                                  |
| ---------------------- | ------------------------------------------------- |
| `docs/architecture.md` | [[Core Concepts]] and related architecture pages. |
| `docs/memory_model.md` | [[Layouts and Typed Memory]].                     |
| `docs/performance.md`  | [[Performance and Benchmarking]].                 |
| `docs/concurrency.md`  | [[Workers and Isolates]].                         |
| `docs/releasing.md`    | [[Maintainer Guide]].                             |
| `docs/roadmap.md`      | This page.                                        |

Keep examples executable and concise. Never put credentials, publishing
tokens, personally identifiable production data, or unverified performance
claims in documentation.

## Current capabilities

The current release line provides:

- Pure Dart compact typed-memory record layouts with scalar, flag, and
  fixed-byte fields.
- Segmented reusable storage, stable record handles, generations, and
  stale-handle detection.
- Synchronous transactions, field-level net-change tracking, versions, and
  bounded change journals.
- Per-record field-filtered subscriptions with immediate, latest, and batched
  state delivery policies.
- A separate Flutter adapter with frame-coalesced listenables and widgets.
- A long-lived bounded byte-batch worker based on transferable byte payloads.
- An executable high-rate Flutter telemetry demonstration, deterministic test
  coverage, benchmarks, and release-oriented CI.

For constraints and non-goals, review [[Core Concepts]],
[[Workers and Isolates]], and [[Troubleshooting and FAQ]].

## Direction of travel

Future work should be driven by representative workloads, compatibility
requirements, and measured profiles rather than theoretical microbenchmarks.
The project roadmap includes:

- Layout code generation for static descriptors, serializers, and validation.
- Explicit native-memory backends with documented ownership and synchronization.
- C and Rust integration layers.
- Atomic snapshot protocols for coordinated multi-record reads.
- Double buffering for producer and consumer pipelines.
- Portable, measurable SIMD-specialized bulk operations.
- Carefully specified multi-writer support.
- More delivery policies and per-subscriber backpressure instrumentation.
- Optional Riverpod and Bloc adapters as external packages, not dependencies of
  the core data plane.
- Persistent journal adapters for acknowledged lossless domain events.
- More detailed allocation, latency, and memory telemetry in benchmarks.
- Automated cross-platform benchmark comparison and regression thresholds once
  representative workload suites exist.

The project will not claim transparent shared Dart-heap memory between
isolates, universal speed advantages, or lossless delivery from a coalescing
state API. Any native or concurrency extension must define copying,
synchronization, ownership, shutdown, and failure behavior before it becomes
public.

## Reporting a problem or proposing work

Use the repository issue tracker for defects, reproducible performance
regressions, documentation gaps, and focused feature proposals:

<https://github.com/JohannesHupp/pulse_slab/issues>

For a performance issue, include the Dart and Flutter versions, target
platform, build mode, record layout, update pattern, subscriber masks,
delivery policy, journal settings, and a minimal reproducible benchmark where
possible. This information makes trade-offs reviewable and avoids tuning for a
non-representative workload.
