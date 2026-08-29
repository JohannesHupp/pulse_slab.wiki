# Troubleshooting and FAQ

This page helps identify the difference between an expected bounded-delivery
result and an application error. Most failures are explicit by design: the
store validates ownership, layout membership, record lifetime, and transaction
boundaries at runtime.

## A listener was not called

Check these conditions in order:

1. The transaction produced a net change. Writing the same value does not
   increment the version, enter the journal, or notify subscribers.
2. The subscribed field mask intersects the committed dirty mask. A mask of
   `0` selects all fields; otherwise the listener runs only if
   `subscriptionMask & changeMask != 0`.
3. The subscription was not disposed and the record was not released.
4. The delivery policy has actually reached its delivery boundary.

`DeliveryPolicy.immediate` invokes matching listeners after commit.
`DeliveryPolicy.latest` and `DeliveryPolicy.batched` retain state until
`store.flush()` is called. A Flutter binding uses its own UI delivery policy,
which is frame-coalesced by default. See [[Transactions and Delivery]] and
[[Flutter Integration]].

## The latest or batched listener has not run yet

This is expected until a flush boundary occurs:

```dart
store.flush();
```

`latest` keeps one latest relevant change per subscription. `batched` keeps
compact pending changes subject to its configured bound. These policies are for
replaceable state, not for acknowledged domain events. If every event must be
observed, route it through an explicit lossless, acknowledged transport rather
than a store subscription or change journal.

## A handle is stale

`StaleRecordHandleException` means a `RecordHandle` no longer identifies the
same live record. Common causes are:

- The record was released.
- Its slot was later reused and its generation changed.
- The handle belongs to another `PulseStore`.
- The owning store was disposed.

Do not reconstruct handles from numeric coordinates, cache them after a record
is released, or pass them between store ownership domains. Keep the live handle
with the model/entity that owns the record, and dispose any subscription before
or during that entity's teardown.

## Reading or subscribing fails during a transaction

Transactions are synchronous atomic boundaries. Outside readers and new
subscriptions cannot observe bytes while a transaction is actively writing.
Read from `TransactionRecordWriter.get` inside the callback instead:

```dart
store.transaction((transaction) {
  final writer = transaction.write(handle);
  final before = writer.get(temperature);
  writer.set(temperature, before + 0.5);
});
```

Do not return a `Future` from `transaction` or `update`, start a nested
transaction, or retain a writer for later use. These patterns would create an
ambiguous commit boundary and are rejected. See [[Transactions and Delivery]].

## A field access or layout construction fails

`LayoutException` and `FieldAccessException` usually indicate a schema
mismatch. Verify that:

- Every field descriptor is added to exactly one layout.
- Field names are unique within a layout.
- A reader or writer uses a descriptor from that record's exact layout.
- Explicit offsets do not overlap and satisfy the selected alignment.
- The layout contains no more than 31 dirty-tracked fields.
- A byte value has the fixed length required by `BytesField` or
  `FixedBytesField`.

Use field descriptor instances as stable application-level constants or
long-lived fields. Do not look up a field by string on a hot path or recreate
descriptors for each write. See [[Layouts and Typed Memory]].

## The journal reports overwrites or rejected changes

The journal is bounded by design. Its observations are not a second source of
truth; committed record state remains current even if a journal admission is
rejected.

| Symptom               | Meaning                                                             | Typical response                                            |
| --------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------- |
| Rising utilization    | Consumers retain observations for too long.                         | Drain faster or increase capacity after measuring.          |
| Overwrite count rises | `overwriteOldest` replaced older state observations.                | Use only when newest state is sufficient.                   |
| Rejected count rises  | `rejectNewest` preserved older observations and refused newer ones. | Consume sooner, resize, or change the application protocol. |

Neither setting is valid for lossless events. A lossless source must apply
backpressure, persist an acknowledged queue, or use another reliable protocol.

## Flutter widgets rebuild unexpectedly or do not rebuild

For unnecessary rebuilds:

- Pass the smallest useful `fields` mask to `ReactiveRecordBuilder` or
  `ReactiveRecordListenable`.
- Avoid placing a broad `fields: 0` subscription high in a widget tree when a
  lower, narrower subscription is sufficient.
- Use the default `FlutterDeliveryPolicy.frame` for visual state rather than
  `immediate`.

For missing rebuilds:

- Verify that the selected mask includes the field written by the transaction.
- In `FlutterDeliveryPolicy.manual`, call `flush()` on the listenable in the
  controlled render or test boundary.
- In a widget test, pump the scheduled frame after a frame-delivery change.
- Supply `unavailableBuilder` when a record can be released while the widget
  remains mounted.

The telemetry example intentionally shows input updates exceeding UI
deliveries. That difference demonstrates filtering and coalescing, not
silently lost record state.

## The telemetry example reports simulation drops

The example deliberately caps work performed in one timer tick to keep the UI
responsive. At extreme configured rates, elapsed time can request more updates
than the cap permits; the remainder is reported as simulation drops. This is a
property of the demonstration producer, not a dropped `PulseStore` commit.

Use profile mode when evaluating UI behavior:

```powershell
cd packages/pulse_slab_flutter/example
flutter run --profile
```

Compare processed updates, UI deliveries, coalesced notifications, widget
rebuilds, journal utilization, and simulation drops together. See
[[Telemetry Example]] and [[Performance and Benchmarking]].

## A byte-batch worker applies backpressure or fails

`WorkerBackpressureException` means the caller exceeded the configured
`maxInFlight` limit. Do not retry in a tight loop. For replaceable state,
retain only the newest pending source batch and retry after a result completes.
For lossless data, await capacity or use an acknowledged upstream queue.

`ByteBatchWorkerException` represents worker startup, processing, protocol, or
unexpected-isolate failure. Observe and handle the future returned by `submit`,
then call `close()` during application shutdown. A `Uint8List` passed through
the worker is transferred as bytes; it is not shared mutable memory with the
worker isolate. See [[Workers and Isolates]].

## A package is installed but unavailable in pub.dev search

New pub.dev packages may be directly accessible by URL before global search
indexes and search ranking refresh. Confirm the exact package page first:

- <https://pub.dev/packages/pulse_slab>
- <https://pub.dev/packages/pulse_slab_flutter>

Check package metadata, README, versions, and publisher visibility. Search
discoverability is controlled by pub.dev and can lag a successful publication;
it is not evidence that the package upload failed.

## Publication, tags, or GitHub Releases fail

Use the following checks:

1. Confirm the package has a new semantic version and a matching changelog
   heading.
2. Verify the exact package-specific tag exists, such as
   `pulse_slab-v0.2.0-beta.2`.
3. Confirm the `pub-dev` GitHub environment allows `main` and both package tag
   patterns.
4. Confirm pub.dev trusted publishing authorizes this repository and the exact
   tag pattern for the relevant package.
5. Confirm `RELEASE_TAG_TOKEN` is an environment secret with repository
   contents write permission.
6. Run `dart pub publish --dry-run` from the package or detached publication
   snapshot to inspect archive validation errors.

If pub.dev upload already succeeded but GitHub Release creation did not, use
the GitHub backfill workflow for the existing package tag. Do not republish an
immutable pub.dev version or move the existing tag. See [[Maintainer Guide]].

## Does Pulse Slab provide shared isolate memory or FFI observability?

No. A store is single-isolate and single-writer. Normal Dart heap objects,
typed-data buffers, and record handles are not freely shareable mutable state
between isolates. The provided worker transfers byte ownership using
`TransferableTypedData`. A future native backend would require an explicit
ownership, synchronization, lifecycle, and failure contract.
