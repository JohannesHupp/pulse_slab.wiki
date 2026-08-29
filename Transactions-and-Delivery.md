# Transactions and Delivery

This page explains when a write becomes visible, how Pulse Slab avoids redundant
notifications, and how a consumer can choose an explicit delivery cadence.

## Transactional write contract

A **PulseStore** owns its state synchronously. Every mutation happens inside one
non-nestable transaction. The public entry points are **transaction** for a
multi-record group and **update** for a concise one-record update.

```dart
store.transaction((transaction) {
  final first = transaction.write(sensorA);
  final second = transaction.write(sensorB);

  first.set(temperature, 42.5);
  first.set(status, 0x02);
  second.set(temperature, 38.0);
});
```

```dart
store.update(sensorA, (writer) {
  writer.set(temperature, 42.5);
});
```

Both callbacks must complete synchronously. Returning a **Future** is rejected
and rolls back the synchronous prefix. Do asynchronous decoding, I/O, or
waiting before opening the transaction; then commit the already prepared values
inside a short synchronous callback.

A transaction has one writer per touched handle. Repeated calls to
**transaction.write** for the same handle refer to the same pending record
state, so field masks and the final commit merge naturally.

```mermaid
flowchart LR
  Start[Start synchronous transaction] --> Touch[Obtain record writer]
  Touch --> Set[Set one or more fields]
  Set --> Compare[Compare final bytes with snapshot]
  Compare --> Net{Net change?}
  Net -->|No| Finish[Return with no publication]
  Net -->|Yes| Version[Advance record version once]
  Version --> Journal[Append compact journal change]
  Journal --> Route[Route matching subscriptions]
  Route --> Finish
```

## Commit, rollback, and visibility

For each record with a final change, successful commit performs these steps:

1. Advances that record's version exactly once.
2. Creates one compact **RecordChange** for subscriptions.
3. Appends at most one corresponding **ChangeRecord** to the journal.
4. Routes the committed change to subscriptions whose field mask matches.

A transaction that throws before commit restores all captured record bytes. It
does not advance versions, append journal entries, or notify subscriptions.
Nested transactions are rejected. While a transaction is active, the store also
rejects ordinary record reads, allocation, release, subscriptions, and flushes;
use the transaction writer for in-transaction reads.

A listener runs only after a successful commit. If a listener throws, the
committed state is **not** rolled back. Pulse Slab continues traversing eligible
listeners, then rethrows the first listener failure with its original stack
trace after the traversal ends.

The store uses a reusable internal snapshot arena for rollback. A record image
is captured only when its first real write in the transaction needs it. The
arena is retained and reused by later transactions, so an ordinary update does
not require one heap object per written field.

## Dirty tracking and final masks

Calling **TransactionRecordWriter.set** returns whether the encoded field bytes
changed at that moment:

```dart
store.update(sensor, (writer) {
  final bool changed = writer.set(temperature, 42.5);
  print(changed);
});
```

The writer's **changedMask** describes fields that differed at least once during
the transaction. The final **RecordChange.fieldMask** is stricter: it contains
only fields whose final bytes differ from their pre-transaction bytes.

```dart
store.update(sensor, (writer) {
  writer.set(temperature, 50.0);
  writer.set(temperature, 42.5); // Restores the original value.
});
```

If 42.5 was the original stored value, the transaction above has no net change.
It produces no version increment, no journal entry, and no notification.
Likewise, writing an already equal value does not mark the record dirty.

This final comparison matters when a transaction applies intermediate
normalization or clamping rules. Consumers observe committed state, not
temporary values that existed only inside a transaction.

## Record changes

Core listeners receive a compact **RecordChange**:

| Property      | Meaning                                                |
| ------------- | ------------------------------------------------------ |
| **handle**    | The stable identity of the changed record.             |
| **version**   | The record version after commit.                       |
| **fieldMask** | The union of fields whose final encoded bytes changed. |

The change deliberately does not contain a copied record image. A listener
reads the latest committed state through its handle:

```dart
final subscription = store.watch(
  sensor,
  fields: temperature.mask | status.mask,
  listener: (change) {
    final reader = store.read(change.handle);
    final double value = reader.get(temperature);
    print('Version ' + change.version.toString() + ': ' + value.toString());
  },
);
```

The state read is current committed state. A deferred listener can observe a
later version than the change that made it eligible, which is intentional:
deferred policies are state-oriented, not historical replay.

## Field-filtered subscriptions

A subscription is stored in the bucket for one handle. Pulse Slab does not scan
a global listener list for every record update.

```dart
final StoreSubscription subscription = store.watch(
  sensor,
  fields: temperature.mask,
  policy: DeliveryPolicy.latest,
  listener: (change) {
    // Status-only changes do not reach this listener.
  },
  onInvalidated: () {
    // The record was released, or the store was disposed.
  },
);
```

The field selection is the union of **Field.mask** values. A selection of zero
means every field. A nonzero selection is validated against the handle's layout
when the subscription is created.

Dispose a subscription when its consumer ends:

```dart
subscription.dispose();
```

Disposal is idempotent. Releasing a record automatically invalidates its
subscriptions and invokes optional **onInvalidated** callbacks once. Disposing a
subscription manually does not invoke that callback.

## Delivery policies

Each subscription selects one **DeliveryPolicy**:

| Policy        | When the listener runs                                 | What is retained                                                                                | Bound and trade-off                                                                                                       |
| ------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **immediate** | Synchronously after the commit is prepared and routed. | One matching change at a time.                                                                  | Lowest latency; listener work occurs on the committing isolate.                                                           |
| **latest**    | When **PulseStore.flush** is called.                   | At most one pending change per subscription. Later changes merge masks and replace the version. | Update-rate independent pending state; older observations are deliberately coalesced.                                     |
| **batched**   | When **PulseStore.flush** is called.                   | Each queued matching delivery, in FIFO order.                                                   | The global bounded queue has **maxBatchedDeliveries** entries; when full, its oldest replaceable delivery is overwritten. |

For state such as UI telemetry, **latest** is generally the right default.
For a small bounded amount of ordered state observation, use **batched**. Use
**immediate** only when a synchronous consumer genuinely needs each matching
committed update and its work is known to be small.

The default store configuration is:

```dart
final store = PulseStore(
  segmentCapacity: 1024,
  journalCapacity: 4096,
  maxBatchedDeliveries: 1024,
  maxReentrantImmediateDeliveries: 1024,
);
```

The latest queue is bounded by the number of active latest subscriptions, not
by the number of updates: one subscription has at most one pending latest
delivery.

## Flushing deferred work

Call **flush** at a deliberate scheduling boundary:

```dart
final int delivered = store.flush();
print('Delivered $delivered deferred notifications.');
```

A flush delivers pending latest notifications first, then pending batched
notifications. Within each category, order is deterministic. Changes created
while a flush listener runs remain pending for a subsequent flush; this avoids
surprising reentrant traversal of the same deferred batch.

Do not call **flush** from a delivery callback. The store rejects that use to
keep flush boundaries clear. A Flutter adapter can schedule this boundary once
per frame; see [[Flutter Integration]].

## Deterministic ordering and listener mutation

For one transaction, changed records are committed in the order their handles
were first obtained from **transaction.write**. For one record, subscriptions
are visited in registration order. A field filter is applied before delivery.

The implementation supports common listener lifecycle changes safely:

- A listener added during dispatch does not receive the change currently being
  traversed.
- A listener disposed during dispatch is skipped for the remainder of that
  traversal.
- Releasing a record from a callback invalidates its remaining subscriptions;
  pending callbacks for them are skipped.
- A listener exception does not prevent later eligible listeners from running.

These rules make subscription cleanup deterministic without allocating a new
global listener list for every commit.

## Reentrant commits

A listener may begin a new transaction because the original transaction has
already committed before callbacks run. Pulse Slab avoids recursive immediate
dispatch: changes produced while immediate listeners are being traversed are
placed in a bounded reentrant-immediate queue and are delivered after the
current traversal reaches them.

The queue capacity is **maxReentrantImmediateDeliveries**. If it fills, the
oldest replaceable immediate delivery is overwritten and
**droppedReentrantImmediateDeliveryCount** increases. This is another reason to
keep immediate listeners short and to use **latest** for state consumers that
can coalesce.

Deferred policies invoked reentrantly are queued or merged according to their
normal rules. A transaction remains non-nestable: opening a transaction while
another transaction callback is still active is an error.

## The bounded change journal

Every net-changing record transaction attempts to append a compact
**ChangeRecord** to **store.journal**. Its columns store segment, slot,
generation, version, and field mask in typed data. Journal reads materialize a
small change value only when an application asks for one.

```dart
final ChangeRecord? next = store.journal.take();

final List<ChangeRecord> retained = store.journal.drain();

print(store.journal.utilization);
print(store.journal.overwrittenCount);
print(store.journal.rejectedCount);
```

The journal has fixed capacity for its lifetime. Configure its behavior with
**JournalOverflowPolicy**:

| Policy              | When full                                                                   | State commit | Diagnostic counter                                                   |
| ------------------- | --------------------------------------------------------------------------- | ------------ | -------------------------------------------------------------------- |
| **overwriteOldest** | Drops the oldest unread journal observation and retains the newest one.     | Continues.   | **overwrittenCount** increases.                                      |
| **rejectNewest**    | Keeps the current retained observations and declines the new journal entry. | Continues.   | **rejectedCount** and store **rejectedJournalChangeCount** increase. |

A rejecting journal does not reject the record-state commit or its matching
subscription deliveries. The journal is a bounded state-observation channel,
not a transaction admission controller.

## Metrics for operational visibility

The store exposes counters suitable for a dashboard or a stress test:

| Counter                                    | What it indicates                                                                     |
| ------------------------------------------ | ------------------------------------------------------------------------------------- |
| **committedChangeCount**                   | Records with net changes committed since store creation.                              |
| **deliveredNotificationCount**             | Listener invocations actually performed.                                              |
| **latestCoalescedDeliveryCount**           | Latest-policy updates merged into an existing pending delivery.                       |
| **droppedBatchedDeliveryCount**            | Oldest batched state deliveries overwritten because their fixed queue was full.       |
| **droppedReentrantImmediateDeliveryCount** | Oldest reentrant immediate deliveries overwritten because their fixed queue was full. |
| **rejectedJournalChangeCount**             | Committed changes not retained by a full rejecting journal.                           |
| **journal.utilization**                    | Current fraction of journal capacity occupied by unread entries.                      |
| **transactionScratchCapacityInBytes**      | Reusable rollback arena capacity retained by the store.                               |
| **transactionScratchPeakBytes**            | Largest rollback footprint observed for one transaction.                              |

Interpret these as evidence about a specific workload. They are not a claim that
all applications should use the same capacities or delivery policy.

## Replaceable state versus lossless events

The journal, latest delivery, batched delivery, and Flutter frame coalescing are
designed for current state. Under pressure, some past state observations may be
merged, overwritten, or rejected while the current record bytes still advance.

For a lossless domain event, use a protocol with application-level
acknowledgement and backpressure. It can write the resulting current projection
into Pulse Slab, but it should not rely on a state subscription or journal entry
as the sole durable record of an event.

Continue with [[Flutter Integration]] for frame-coalesced UI delivery or
[[Performance and Benchmarking]] for capacity sizing and measurement.
