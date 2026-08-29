# Public API Reference

This page maps the supported public API. Use generated API documentation for
parameter-level DartDoc and the conceptual Wiki pages for lifecycle,
performance, and delivery guidance.

- Core API: <https://pub.dev/documentation/pulse_slab/latest/>
- Flutter API: <https://pub.dev/documentation/pulse_slab_flutter/latest/>

## Import paths

```dart
import 'package:pulse_slab/pulse_slab.dart';
```

Flutter applications normally use a single import. It re-exports the core
types:

```dart
import 'package:pulse_slab_flutter/pulse_slab_flutter.dart';
```

Do not import implementation files under `lib/src`; they are not part of the
public compatibility contract.

## Layouts and field descriptors

| Type                            | Purpose                                                          |
| ------------------------------- | ---------------------------------------------------------------- |
| `Field<T>`                      | Base descriptor with stable name, offset, index, and dirty mask. |
| `RecordLayout`                  | Immutable aligned fixed-layout record schema.                    |
| `Int8Field`, `Uint8Field`       | Signed and unsigned 8-bit integer fields.                        |
| `Int16Field`, `Uint16Field`     | Signed and unsigned 16-bit integer fields.                       |
| `Int32Field`, `Uint32Field`     | Signed and unsigned 32-bit integer fields.                       |
| `Int64Field`, `Uint64Field`     | Signed and unsigned 64-bit bit-pattern fields.                   |
| `Float32Field`, `Float64Field`  | IEEE 754 floating-point fields.                                  |
| `BoolField`                     | One-byte boolean field.                                          |
| `BytesField`, `FixedBytesField` | Fixed-width byte fields.                                         |
| `ByteView`                      | Read-only zero-copy view of a live fixed-byte field.             |
| `FieldMask`                     | Integer type alias for a portable dirty-field mask.              |

Create descriptors once, bind them to one `RecordLayout`, and use the same
objects in reads, writes, and subscription filters. See
[[Layouts and Typed Memory]].

## Store, records, and transactions

| Type or member                      | Purpose                                                                                         |
| ----------------------------------- | ----------------------------------------------------------------------------------------------- |
| `PulseStore`                        | Owns segmented record memory, journal, subscriptions, delivery queues, and transactional state. |
| `PulseStore.allocate(layout)`       | Allocates a zero-initialized live record.                                                       |
| `PulseStore.read(handle)`           | Returns a checked immutable `RecordReader`.                                                     |
| `PulseStore.update(handle, action)` | Performs a concise synchronous one-record update.                                               |
| `PulseStore.transaction(action)`    | Performs one synchronous non-nested multi-record transaction.                                   |
| `PulseStore.release(handle)`        | Releases a record and invalidates its record subscriptions.                                     |
| `PulseStore.flush()`                | Delivers pending `latest` and `batched` state notifications.                                    |
| `PulseStore.dispose()`              | Releases store-owned resources and invalidates subscriptions.                                   |
| `RecordHandle`                      | Stable opaque record identity with segment, slot, and generation data.                          |
| `RecordReader`                      | Immutable latest committed record accessor.                                                     |
| `WriteTransaction`                  | Transaction-scoped facade that provides controlled writers.                                     |
| `TransactionRecordWriter`           | Mutable accessor valid only while its transaction is active.                                    |

Read [[Core Concepts]] and [[Transactions and Delivery]] before designing
record lifetime or retaining any of these objects.

## Changes, journal, and subscriptions

| Type or member          | Purpose                                                                            |
| ----------------------- | ---------------------------------------------------------------------------------- |
| `RecordChange`          | Compact committed notification: handle, version, and dirty mask.                   |
| `RecordChangeListener`  | Callback invoked for an accepted state change.                                     |
| `StoreSubscription`     | Disposable per-record subscription.                                                |
| `PulseStore.watch(...)` | Registers a record listener with an optional field mask and delivery policy.       |
| `DeliveryPolicy`        | `immediate`, `latest`, or `batched` state delivery cadence.                        |
| `ChangeRecord`          | Compact journal representation using segment, slot, generation, version, and mask. |
| `ChangeJournal`         | Fixed-capacity typed-column ring journal.                                          |
| `JournalOverflowPolicy` | `overwriteOldest` or `rejectNewest` behavior for a full journal.                   |

Selected field masks use bitwise OR:

```dart
final visibleFields = temperature.mask | status.mask;
```

Use `0` only when a consumer genuinely needs every field. State subscriptions
and journals are bounded observations, not a lossless event API.

## Operational counters

`PulseStore` exposes counters and capacities that help diagnose a workload:

| Member                                             | Meaning                                                         |
| -------------------------------------------------- | --------------------------------------------------------------- |
| `liveRecordCount`, `segmentCount`, `totalCapacity` | Current segmented-memory occupancy.                             |
| `committedChangeCount`                             | Successful record state commits.                                |
| `deliveredNotificationCount`                       | Listener callbacks actually invoked.                            |
| `latestCoalescedDeliveryCount`                     | Latest-state updates merged into existing pending deliveries.   |
| `droppedBatchedDeliveryCount`                      | Oldest bounded batched deliveries overwritten.                  |
| `droppedReentrantImmediateDeliveryCount`           | Oldest reentrant immediate deliveries overwritten at the bound. |
| `rejectedJournalChangeCount`                       | Committed changes omitted from a full `rejectNewest` journal.   |
| `transactionScratchCapacityInBytes`                | Retained high-water rollback arena capacity.                    |
| `transactionScratchPeakBytes`                      | Largest rollback snapshot footprint observed.                   |

Interpret counters together with input rate and application correctness needs.
A larger count alone is not automatically an error. See
[[Performance and Benchmarking]].

## Background byte-batch worker

| Type                          | Purpose                                                   |
| ----------------------------- | --------------------------------------------------------- |
| `ByteBatchWorker`             | Long-lived bounded worker isolate for byte batches.       |
| `ByteBatchWorker.start`       | Starts the worker and waits for readiness.                |
| `ByteBatchWorker.submit`      | Transfers a `Uint8List` batch for processing.             |
| `ByteBatchWorker.close`       | Stops acceptance and shuts down after accepted work.      |
| `ByteBatchWorkerConfig`       | Built-in transform, frame size, and in-flight bound.      |
| `ByteBatchTransform`          | `passthrough` or `frameChecksum`.                         |
| `ByteBatchResult`             | Sequence, received bytes, checksum, and frame count.      |
| `WorkerBackpressureException` | Submission exceeded `maxInFlight`.                        |
| `ByteBatchWorkerException`    | Startup, remote processing, protocol, or isolate failure. |

See [[Workers and Isolates]] for transfer ownership and error semantics.

## Flutter bindings

| Type                               | Purpose                                                              |
| ---------------------------------- | -------------------------------------------------------------------- |
| `FlutterDeliveryPolicy`            | Flutter notification cadence: `immediate`, `frame`, or `manual`.     |
| `FrameCoalescingNotifier`          | Lightweight `ChangeNotifier` that combines matching pending changes. |
| `ReactiveRecordListenable`         | `ValueListenable<RecordReader>` bound to one store record.           |
| `ReactiveRecordBuilder`            | Field-filtered, lifecycle-safe record widget builder.                |
| `ReactiveRecordWidgetBuilder`      | Builder callback with the latest committed reader.                   |
| `ReactiveRecordUnavailableBuilder` | Optional builder when a watched record becomes unavailable.          |

The Flutter adapter is in `pulse_slab_flutter`; it depends on and re-exports
the core API. See [[Flutter Integration]].

## Exceptions

All core store errors derive from `PulseSlabException`:

| Exception                    | Typical cause                                                               |
| ---------------------------- | --------------------------------------------------------------------------- |
| `LayoutException`            | Invalid layout, duplicate field, invalid offset, or field descriptor reuse. |
| `FieldAccessException`       | A field does not belong to the record layout being accessed.                |
| `StaleRecordHandleException` | Handle targets a released or generation-mismatched slot.                    |
| `RecordBoundsException`      | Handle coordinates are outside store memory.                                |
| `ReleasedRecordException`    | Operation requires a live record but its slot is released.                  |
| `VersionOverflowException`   | A record cannot advance without losing portable version precision.          |
| `StoreDisposedException`     | Operation occurred after the store was disposed.                            |

Non-core worker exceptions are described above. See
[[Troubleshooting and FAQ]] for recovery guidance.
