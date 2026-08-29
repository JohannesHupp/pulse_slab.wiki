# Performance and Benchmarking

Pulse Slab is built for workloads where data arrives more often than every
consumer can usefully react to it. Its performance model is not "notify less
often at any cost"; it is to commit important state promptly, then make
delivery, retention, and UI work explicit and bounded.

Performance results are always workload-, device-, SDK-, build-mode-, and
configuration-dependent. The package provides mechanisms and benchmarks, not a
universal speed claim.

## Where the work goes

```mermaid
flowchart LR
  Input[Input bytes or scalar values] --> Write[Transaction writers]
  Write --> Memory[Typed-memory record slots]
  Memory --> Commit[Net-change comparison and version]
  Commit --> Journal[Bounded change journal]
  Commit --> Match[Per-record field-filtered subscriptions]
  Match --> Core[Core consumers]
  Match --> Flutter[Frame-coalesced Flutter consumers]
```

The main design choices are:

- **Fixed-layout typed memory:** scalar values live in typed-data-backed
  segment storage rather than a heap object per record update.
- **Stable field descriptors:** layouts resolve offsets once; reads and writes
  use descriptors and do not search by field name in the hot path.
- **Reusable slots:** released records can reuse slots with generation-checked
  handles, avoiding relocation of live records during segment growth.
- **Transaction merging:** many writes to the same record in one transaction
  produce at most one net record change, version increment, journal entry, and
  matching delivery decision.
- **Per-record subscriptions:** a changed record visits only its own
  subscription bucket, and each listener can select a field mask.
- **Bounded delivery:** journals, batched deliveries, reentrant immediate
  delivery, and worker in-flight work have explicit limits.
- **Frame delivery for Flutter:** the adapter can accept many core commits and
  notify a widget at most once per rendered frame by default.

These choices reduce redundant work in the intended workload. They do not
eliminate all allocations or make every object-model application slower.

## Transaction allocation behavior

When a transaction first changes a record, the store lazily captures the
original bytes needed for rollback and final net-change detection. It keeps this
data in a reusable, store-owned typed-data scratch arena. A write that is later
restored to its original bytes has no net commit, version increment, journal
entry, or notification.

The scratch arena grows to the largest rollback footprint it has seen and is
reused by later transactions. This is a deliberate high-water-mark trade-off:

- It avoids repeatedly allocating a full temporary record copy on a steady
  high-throughput path.
- A one-time unusually large transaction can retain that larger arena until
  the store is disposed.
- `PulseStore.transactionScratchCapacityInBytes` and
  `PulseStore.transactionScratchPeakBytes` make this retained capacity visible.

If retaining the high-water capacity is undesirable, isolate occasional bulk
work in an appropriately scoped short-lived store or reconsider the transaction
shape. Measure before adding complexity.

## Capacity and policy trade-offs

Choose explicit bounds from the delivery semantics of the application:

| Setting or structure              | What a larger value costs                                | What it protects                                                                  |
| --------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `segmentCapacity`                 | More up-front typed-memory capacity in each new segment. | Fewer segment allocations for a layout with many live records.                    |
| `journalCapacity`                 | More fixed journal storage.                              | More replaceable change observations before a journal consumer drains it.         |
| `maxBatchedDeliveries`            | More fixed delivery queue entries.                       | More pending batched state notifications before oldest pending state is replaced. |
| `maxReentrantImmediateDeliveries` | More fixed reentrant-delivery queue entries.             | More follow-up immediate notifications while a listener traversal is active.      |
| Worker `maxInFlight`              | More pending byte-work memory and latency.               | More admitted worker batches before source-level backpressure is required.        |
| Layout byte fields and alignment  | Larger record stride and segment size.                   | Required binary representation and alignment constraints.                         |

There is no correct default for every product. A current-state dashboard may
prefer a small bounded latest-state path. A lossless command pipeline must use
acknowledgement and persistence outside the replaceable state journal.

## Delivery and UI coalescing

Core delivery policies intentionally make different latency and retention
trade-offs:

| Core policy                | Retention behavior                                                                        | Useful boundary                                     |
| -------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `DeliveryPolicy.immediate` | Delivers matching changes after commit. Reentrant delivery has a fixed replaceable queue. | A synchronous service consumer.                     |
| `DeliveryPolicy.latest`    | Retains one merged latest change per subscription until `PulseStore.flush()`.             | A controller or externally managed render boundary. |
| `DeliveryPolicy.batched`   | Retains compact changes until `PulseStore.flush()`, subject to a fixed queue.             | A consumer that intentionally drains a batch.       |

The Flutter adapter adds an independent UI policy. Its default
`FlutterDeliveryPolicy.frame` schedules at most one Flutter notification per
pending listenable per rendered frame. This is often the right policy for a
screen because a frame can render only one current value per widget anyway.

Use `FlutterDeliveryPolicy.manual` and `ReactiveRecordListenable.flush()` for
deterministic tests or a custom render boundary. Use immediate UI delivery only
when it is genuinely required and the input rate is known to be low.

## Operational counters

Instrument real applications with counters before diagnosing a throughput
problem. These public values distinguish input work, commit work, retention,
and delivery:

| Counter                                             | Meaning                                                                                  |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `PulseStore.committedChangeCount`                   | Records with a net successfully committed state change.                                  |
| `PulseStore.deliveredNotificationCount`             | Core listener invocations performed by the store.                                        |
| `PulseStore.latestCoalescedDeliveryCount`           | Latest-policy changes merged into an already pending delivery.                           |
| `PulseStore.droppedBatchedDeliveryCount`            | Oldest replaceable batched deliveries overwritten by a full queue.                       |
| `PulseStore.droppedReentrantImmediateDeliveryCount` | Oldest replaceable reentrant immediate deliveries overwritten by a full queue.           |
| `PulseStore.pendingReentrantImmediateDeliveryCount` | Reentrant immediate deliveries currently waiting for traversal.                          |
| `PulseStore.rejectedJournalChangeCount`             | Commits not admitted to a full `rejectNewest` journal; the record state still committed. |
| `store.journal.utilization`                         | Fraction of fixed journal capacity currently retained.                                   |
| `store.journal.overwrittenCount`                    | Oldest journal entries replaced under `overwriteOldest`.                                 |
| `store.journal.rejectedCount`                       | New journal entries rejected under `rejectNewest`.                                       |
| `ReactiveRecordListenable.acceptedChanges`          | Matching core changes accepted by a Flutter listenable.                                  |
| `ReactiveRecordListenable.coalescedChanges`         | Accepted UI changes merged before a UI notification.                                     |
| `ReactiveRecordListenable.deliveredNotifications`   | Actual notifications delivered to Flutter listeners.                                     |

Counters describe behavior; they do not by themselves prove that the package is
the bottleneck. Correlate them with source ingress, CPU samples, garbage
collection, frame timing, and application-level latency.

## Run the core benchmarks

The benchmark suite is an executable regression tool, not a published
performance leaderboard. From the repository root:

```powershell
dart pub get
cd packages/pulse_slab
dart run benchmark/pulse_slab_benchmark.dart
```

The default workload size is 50,000 primary operations. To change it in
PowerShell:

```powershell
$env:PULSE_SLAB_BENCHMARK_OPERATIONS = '200000'
dart run benchmark/pulse_slab_benchmark.dart
Remove-Item Env:PULSE_SLAB_BENCHMARK_OPERATIONS
```

On a POSIX shell:

```sh
PULSE_SLAB_BENCHMARK_OPERATIONS=200000 \
  dart run benchmark/pulse_slab_benchmark.dart
```

The suite covers these representative workloads:

1. Sequential typed writes.
2. Random updates across many records.
3. Two-record transaction throughput.
4. Immediate subscription dispatch.
5. Field-filtered subscription dispatch.
6. Latest-policy frame-style coalescing.
7. Allocation and slot reuse.
8. A conventional mutable object baseline.
9. A small callback-list baseline resembling `ChangeNotifier` behavior.

Every result prints elapsed time, operations per second, emitted listener
notifications, intentionally coalesced notifications, and a deterministic
checksum. Where the runtime exposes it, the program also reports process RSS
before and after the suite.

Dart does not expose a portable per-workload allocation counter, so the
benchmark deliberately reports that limitation instead of inventing an
allocation number. RSS is process-wide and includes the Dart VM; it must not be
attributed to one benchmark workload.

## Benchmark method

Use a repeatable method when comparing a change:

1. Run a warm-up; the built-in suite already warms each workload.
2. Use the same Dart or Flutter SDK, build mode, device, OS power state, and
   workload size for before-and-after runs.
3. Repeat measurements and compare distributions, not one best result.
4. Record operations, record count, layout, subscription count, delivery
   policy, and hardware with any reported result.
5. Verify that checksums and expected notification counts still agree; a faster
   run that omits required work is not an optimization.
6. Profile the complete producer-to-consumer path when production input parsing,
   networking, formatting, or painting may dominate the store.

The two simple baselines are deliberately narrow. They make a concrete workload
comparison possible, but they do not model every framework feature or claim
that either approach is universally better.

## Profile the Flutter example

Run the telemetry example in profile mode:

```powershell
cd packages/pulse_slab_flutter/example
flutter run --profile
```

Attach Flutter DevTools and inspect CPU samples, frame timing, rebuilds, and
allocations while increasing the target source rate. Compare the dashboard's
processed input rate with UI deliveries, UI coalescing, widget rebuilds, journal
utilization, journal overwrites, and simulation drops.

The expected healthy observation for a current-state screen is often that
processed inputs exceed UI deliveries. That difference should be explained by
selected-field filtering and deliberate coalescing, not by an invisible
unbounded queue. See [[Telemetry Example]] for exact counter definitions.

## Common performance mistakes

Avoid these patterns before reaching for micro-optimizations:

- Creating layouts, field descriptors, subscriptions, or Flutter listenables
  for each incoming update.
- Selecting all fields for every consumer when a small field mask is enough.
- Calling `flush()` after every `latest` or `batched` write, which defeats the
  selected delivery policy.
- Rebuilding a Flutter tree from a global notifier for unrelated record fields.
- Treating a bounded journal as a lossless event queue.
- Spawning a new isolate for each byte batch instead of reusing a worker.
- Hiding a saturated worker or delivery queue behind an unbounded application
  list.
- Benchmarking debug-mode Flutter output or relying on one machine's rate as a
  public guarantee.

## Related pages

- [[Layouts and Typed Memory]] explains record stride, alignment, and field
  representations.
- [[Transactions and Delivery]] covers transaction and queue semantics.
- [[Flutter Integration]] and [[Telemetry Example]] cover UI-plane work.
- [[Workers and Isolates]] covers bounded background byte processing.
