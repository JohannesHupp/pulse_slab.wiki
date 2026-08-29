# Workers and Isolates

Pulse Slab uses an isolate-ownership model. A `PulseStore`, its typed-memory
segments, record handles, subscriptions, and transaction state belong to one
isolate. The core package includes a focused `ByteBatchWorker` for repeated
background byte processing without pretending that ordinary Dart memory is
shared across isolates.

## Ownership model

```mermaid
flowchart LR
  Source[Network, file, or device bytes] --> Owner[Owning isolate]
  Owner -->|bounded byte batch| Worker[Long-lived worker isolate]
  Worker -->|processed byte result| Owner
  Owner --> Projection[Local PulseStore projection]
  Projection --> CoreConsumers[Core subscriptions]
  Projection --> Flutter[Flutter adapter on UI isolate]
```

The owning isolate is responsible for record allocation, transactions,
subscriptions, journal handling, and applying a worker result to its local
projection store. The worker is responsible only for the byte work it was sent.

Important consequences:

- `Uint8List` and ordinary typed-data buffers are not shared mutable memory
  between Dart isolates.
- A `RecordHandle` is not transferable to a different store or isolate.
- A worker should return a compact result or projection message; the owning
  isolate applies it to the store it owns.
- Flutter widgets and Flutter scheduling remain on the UI isolate.

## The included byte-batch worker

`ByteBatchWorker` is a long-lived isolate with a small, sendable configuration.
It deliberately accepts raw `Uint8List` batches rather than arbitrary callbacks
or closures. A closure could capture unsendable main-isolate state, hide
ownership, and make errors or cancellation ambiguous.

The built-in operations are:

| Transform                          | Behavior                                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `ByteBatchTransform.passthrough`   | Returns the batch with a deterministic checksum.                                                       |
| `ByteBatchTransform.frameChecksum` | Requires a complete sequence of fixed-width frames, then returns the batch, checksum, and frame count. |

Start one worker during application setup, submit work repeatedly, and close it
as part of shutdown:

```dart
import 'dart:typed_data';

import 'package:pulse_slab/pulse_slab.dart';

final worker = await ByteBatchWorker.start(
  config: const ByteBatchWorkerConfig(
    transform: ByteBatchTransform.frameChecksum,
    frameSize: 16,
    maxInFlight: 2,
  ),
);

try {
  final result = await worker.submit(
    Uint8List.fromList(<int>[/* complete 16-byte frames */]),
  );

  print('batch ${result.sequence}: ${result.frameCount} frames');
  print('checksum: ${result.checksum}');

  // Decode result.bytes on this owning isolate, then update a local store.
} finally {
  await worker.close();
}
```

`ByteBatchResult.bytes` is a typed view over the materialized result buffer in
the receiving isolate. It is not a shared mutable view of worker memory or of
the source `Uint8List`.

## Transfer semantics

The worker boundary uses `TransferableTypedData`. It communicates a binary
payload by transfer and materialization; it does not turn either isolate's Dart
heap into shared memory.

Treat input and output as owned data at their respective sides of the protocol:

- Do not rely on mutations of the source `Uint8List` becoming visible to the
  worker after `submit`.
- Do not retain a `RecordReader`, `RecordHandle`, or subscription as though it
  belonged to the worker.
- Decode a returned byte result on the owning isolate and commit the resulting
  scalar state in a local transaction.
- Keep the protocol focused on bytes or small sendable data, with explicit
  sequencing when result order matters.

This model avoids fake shared-memory guarantees and remains compatible with the
fact that Dart isolates have independent heaps.

## Bounded backpressure

`ByteBatchWorkerConfig.maxInFlight` is the maximum number of submitted batches
whose futures have not completed. The default is `2`. When the limit is full,
`submit` throws `WorkerBackpressureException` synchronously before a new queued
task is accepted.

```dart
try {
  final future = worker.submit(bytes);
  final result = await future;
  applyResultToStore(result);
} on WorkerBackpressureException catch (error) {
  // Choose a source-specific policy: retain the latest state, slow the source,
  // or await existing work. Do not append to an unbounded local queue.
  reportBackpressure(error.maxInFlight);
}
```

The correct response depends on the semantics of the input:

| Input kind                | Appropriate backpressure response                                                                   |
| ------------------------- | --------------------------------------------------------------------------------------------------- |
| Replaceable current state | Keep only the latest pending source batch or skip superseded work.                                  |
| Lossless event or command | Pause or acknowledge the producer, persist the event, or use a separate reliable bounded transport. |
| Polling source            | Reduce polling or wait for capacity before requesting more data.                                    |

Never solve overload by silently placing rejected batches into an unbounded
application list. The bounded worker queue is intentional operational feedback.

## Errors and invalid frames

Configuration validates that `frameSize` and `maxInFlight` are greater than
zero. For `frameChecksum`, a submitted byte length that is not divisible by
`frameSize` rejects that specific result future with a
`ByteBatchWorkerException` containing the worker-side error.

Uncaught worker isolate failures and unexpected exits are also surfaced as
`ByteBatchWorkerException`. Pending result futures fail rather than remaining
unresolved. `submit` also throws `StateError` when the worker is not ready or
is closing.

Handle the returned futures. Ignoring them loses both completion information and
the failure signal needed to make source backpressure or recovery decisions.

## Startup and shutdown

`ByteBatchWorker.start` completes only after the worker has supplied its command
port and is ready to accept batches. Do not start a new isolate for each input;
reuse a worker across a run of related work.

Calling `close()`:

1. Prevents new submissions.
2. Requests shutdown after already submitted messages in receive-port order.
3. Waits for the worker stop confirmation.
4. Closes ports and subscriptions in the owning isolate.

`close()` is safe to call more than once; callers receive the same shutdown
future. Close the worker before disposing the service or controller that owns
the result-application path.

## Applying results to a projection store

A typical application protocol keeps the worker generic and applies a decoded
projection in the owner:

```dart
Future<void> processBatch(Uint8List bytes) async {
  final result = await worker.submit(bytes);
  final decoded = decodeTelemetry(result.bytes);

  store.transaction((transaction) {
    for (final sample in decoded) {
      final writer = transaction.write(handleFor(sample.id));
      writer
        ..set(timestampField, sample.timestamp)
        ..set(temperatureField, sample.temperature)
        ..set(statusField, sample.status);
    }
  });
}
```

The sample decoder and handle mapping are application code. Keeping them on the
owning side prevents the worker abstraction from becoming a false generic store
sharing mechanism. It also gives one clear transaction boundary for the local
projection update.

## FFI and native-memory boundary

Neither package requires native compilation. A future native backend must have
an isolated abstraction that documents allocation ownership, pointer lifetime,
thread synchronization, and isolate restrictions. An FFI pointer is not an
observable Pulse Slab record, and it must not be treated as safely shareable
between isolates without an explicit native synchronization protocol.

## Related pages

- [[Core Concepts]] describes store and handle ownership.
- [[Transactions and Delivery]] explains the local projection transaction.
- [[Flutter Integration]] explains why UI notifications are coalesced on the
  UI isolate.
- [[Performance and Benchmarking]] covers measuring worker and projection work
  as part of an end-to-end workload.
