# Core Concepts

Pulse Slab is a reactive **state data plane**. It is optimized for a known
shape of data: many fixed-layout records whose scalar values change frequently.
It treats state mutation, state observation, and UI delivery as separate
problems so that an input rate does not automatically become a listener or
widget rebuild rate.

The central contract is:

> Every accepted write changes the owned state immediately; each consumer is
> delivered only the committed state changes that match its interests and
> delivery policy.

## The data plane and the delivery plane

The core package owns record bytes, versions, transactions, and subscriptions.
It completes a transaction synchronously on the isolate that owns the store.
Consumers can receive every matching change immediately, receive a coalesced
latest state later, or receive a bounded batch later. The optional Flutter
package adds a frame boundary on top of the core delivery mechanism.

```mermaid
flowchart LR
  Input[Input or decoder] --> Write[Write transaction]
  Write --> Memory[Committed typed-memory state]
  Write --> Journal[Bounded change journal]
  Write --> Route[Field-filtered subscription routing]
  Route --> Immediate[Immediate core listener]
  Route --> Deferred[Latest or batched core delivery]
  Deferred --> Flush[Explicit flush]
  Route --> Flutter[Flutter adapter]
  Flutter --> Frame[Frame-coalesced UI notification]
```

The diagram describes state observation, not a lossless event pipeline. See
[[Transactions and Delivery]] for the important difference.

## Vocabulary

| Term               | Meaning                                                                                                                                             |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Field**          | A stable, typed descriptor such as **Float32Field** or **Uint16Field**. Its name is metadata; hot-path access uses its resolved offset.             |
| **Layout**         | A **RecordLayout** that binds fields once, calculates offsets and padding, and defines byte order and record alignment.                             |
| **Record**         | One allocated instance of a layout, stored as bytes in a segment. A record starts zero-initialized.                                                 |
| **Segment**        | A layout-homogeneous typed-memory allocation with a fixed number of slots. Adding capacity creates another segment rather than moving live records. |
| **Slot**           | The location of a record inside one segment. A released slot is reused before a new segment is allocated for the same layout.                       |
| **Handle**         | An immutable **RecordHandle** capability identifying one allocation by segment, slot, generation, layout, and store ownership.                      |
| **Generation**     | A per-slot counter used to reject a handle after its slot has been released and reused.                                                             |
| **Transaction**    | A synchronous, non-nestable write scope that groups mutations and publishes only the final net changes.                                             |
| **Version**        | A monotonic per-record counter. It advances once for each transaction that produces a net change to that record.                                    |
| **Field mask**     | A non-negative integer bit set identifying changed or selected fields. Each layout currently supports up to 31 fields.                              |
| **Change journal** | A fixed-capacity ring buffer of compact state-change metadata. It never contains a record-byte snapshot.                                            |
| **Subscription**   | A handle-local listener with an optional selected-field mask and a delivery policy.                                                                 |

## Record lifetime

Allocate a record from a layout, use its handle, and release it when its
ownership ends. The layout remains the record's format for its entire lifetime.

```mermaid
stateDiagram-v2
  [*] --> Allocated: store.allocate(layout)
  Allocated --> Mutating: store.transaction or store.update
  Mutating --> Allocated: successful commit
  Mutating --> Allocated: rollback after error
  Allocated --> Released: store.release(handle)
  Released --> Reused: later allocation may reuse slot
  Reused --> Allocated: new generation and new handle
  Allocated --> Disposed: store.dispose()
  Released --> [*]
  Disposed --> [*]
```

**PulseStore.allocate** returns a zero-initialized record. Fields do not need
individual initialization before their first read, although an application will
usually write domain-specific defaults in its first transaction.

Each segment holds records with exactly one layout. If a layout needs more
capacity, the store adds another segment for that layout. Existing records stay
in their original segment, so their handles remain valid. This avoids the
identity changes and large copying work associated with resizing one contiguous
record array.

## Handles, generations, and ownership

Use **RecordHandle** as the public identity of a record. It intentionally does
not expose a raw pointer or a mutable byte buffer.

```dart
final handle = store.allocate(sensorLayout);

final reader = store.read(handle);
print(reader.version); // 0 until a net-changing commit occurs.

store.release(handle);
```

A handle includes five safety-relevant properties:

1. The segment index.
2. The slot index in that segment.
3. The generation captured at allocation time.
4. The exact **RecordLayout** instance.
5. An internal identity token for the owning store.

When a record is released, its slot becomes inactive and its generation
advances. A later allocation can use the same physical slot, but it receives a
new handle. Any operation using the old handle fails safely with a stale-handle
error; it cannot read or modify the replacement record. A numerically similar
handle from a different **PulseStore** is also rejected.

Release is a lifecycle boundary. It invalidates subscriptions for that handle
and invokes their optional **onInvalidated** callbacks. Manual
**StoreSubscription.dispose** simply stops that subscription and does not call
**onInvalidated**.

## Readers and controlled writers

**RecordReader** is the normal read interface:

```dart
final record = store.read(handle);
final double temperatureValue = record.get(temperature);
final int version = record.version;
```

A reader revalidates the handle on access and does not expose a mutable numeric
buffer. This prevents ordinary application code from silently bypassing dirty
tracking, versioning, journaling, and subscriptions.

Mutation is available only through **TransactionRecordWriter**, obtained from a
store transaction:

```dart
store.transaction((transaction) {
  final writer = transaction.write(handle);
  writer.set(temperature, 42.5);
  writer.set(status, 0x02);

  // Reads here observe the in-transaction value.
  final double current = writer.get(temperature);
  print(current);
});
```

The writer has a limited lifetime. Retaining it after the transaction callback
returns is harmless, but any later read or write through it throws. A retained
**RecordReader** also rejects access while a store transaction is active, which
prevents synchronous code from observing partly mutated record bytes. Read
through the transaction writer while inside the transaction instead.

## Versions and net state changes

Every newly allocated record starts at version **0**. A successful transaction
advances a changed record exactly once, regardless of how many field writes it
contains. A transaction may modify several records; each record with a net
change receives its own increment and its own compact change record.

The package compares the final bytes for fields touched by a transaction with
their pre-transaction bytes. This has two useful consequences:

- Writing an equal value does not mark the field dirty or advance the version.
- Writing a value and restoring the original value before commit produces no
  net field change, no version increment, and no notification for that field.

Versions are represented within the portable exact-integer range shared by
Dart VM and JavaScript targets. They do not wrap: a record that reaches the
maximum supported version fails explicitly rather than appearing current after
an overflow.

## Field masks are a routing tool

Each bound field has a stable **mask** bit. Build masks once at setup time and
reuse them in subscriptions:

```dart
final FieldMask displayFields = temperature.mask | status.mask;

final subscription = store.watch(
  handle,
  fields: displayFields,
  listener: (change) {
    // The callback runs only when at least one selected bit changed.
  },
);
```

Use **fields: 0** to observe all fields. **RecordLayout.maskFor** is also useful
when setup code already has a collection of field descriptors:

```dart
final FieldMask displayFields = sensorLayout.maskFor(
  <Field<Object?>>[temperature, status],
);
```

The mask limit is 31 fields per layout. It is deliberate: Dart JavaScript
bitwise operations use signed 32-bit semantics, so reserving the sign bit keeps
every mask portable, non-negative, and exact.

## Store and isolate ownership

A **PulseStore** has one synchronous writer at a time and belongs to the
isolate where it was created. It is safe to create multiple independent stores,
but a record handle belongs only to its issuing store. The package does not
claim that ordinary Dart heap objects, **Uint8List**, or typed-memory segments
are shared mutable memory between isolates.

For background processing, keep ownership explicit: a worker can decode or
transform data and send a compact batch to the isolate that owns the UI-facing
store. The built-in byte-batch worker uses **TransferableTypedData** for that
purpose. See [[Workers and Isolates]].

## State is not a lossless event log

Pulse Slab stores the current value of each field. Its journal, **latest**
delivery policy, and frame-coalesced Flutter delivery are intentionally allowed
to replace older state observations when a consumer cannot keep up. That is
appropriate for values such as temperature, position, counters displayed as a
latest value, or status flags.

Do not use these replaceable channels as an acknowledged domain-event transport
for requirements such as payments, audit entries, commands, or exactly-once
processing. Use a separate durable or backpressured event protocol for those
requirements, then project the resulting current state into Pulse Slab.

## Next steps

- [[Layouts and Typed Memory]] explains fields, alignment, byte order, and
  fixed-byte views.
- [[Transactions and Delivery]] explains commits, rollbacks, journals,
  subscription policies, and reentrancy.
- [[Flutter Integration]] shows how the optional adapter maps core changes to
  minimal widget rebuilds.
