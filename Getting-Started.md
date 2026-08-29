# Getting Started

This page builds a complete core data flow: define a record, allocate it,
commit a transaction, read the current state, observe selected fields, and
dispose resources.

## Choose a package

Use the core package when the process does not need Flutter:

```yaml
dependencies:
  pulse_slab: ^0.2.0-beta.2
```

Use the Flutter adapter in a Flutter application. It includes the core API:

```yaml
dependencies:
  pulse_slab_flutter: ^0.2.0-beta.2
```

Always select the current compatible release shown on pub.dev. Do not add both
packages to one Flutter application unless there is a specific dependency
management reason to do so.

## Create stable field descriptors and a layout

Create field descriptors once during application setup. Add them to exactly one
`RecordLayout`, then retain the descriptor instances for all reads, writes, and
subscriptions.

```dart
import 'package:pulse_slab/pulse_slab.dart';

final timestamp = Float64Field('timestamp');
final temperature = Float32Field('temperature');
final status = Uint16Field('status');

final sensorLayout = RecordLayout(
  name: 'SensorState',
  fields: <Field<Object?>>[
    timestamp,
    temperature,
    status,
  ],
);
```

`RecordLayout` calculates offsets and padding once. A hot-path access uses the
field descriptor's resolved offset; it does not search for a field by name.
See [[Layouts and Typed Memory]] for supported field types, explicit offsets,
and byte order.

## Allocate a record and commit state

Create a store for one ownership domain. `segmentCapacity` controls the number
of records in a segment; `journalCapacity` bounds retained change observations.

```dart
final store = PulseStore(
  segmentCapacity: 256,
  journalCapacity: 1024,
);

final sensor = store.allocate(sensorLayout);

store.transaction((transaction) {
  final writer = transaction.write(sensor);
  writer.set(timestamp, 1234.0);
  writer.set(temperature, 42.5);
  writer.set(status, 0x02);
});
```

The transaction commits synchronously. If all writes affect one record, that
record receives at most one version increment, one merged dirty mask, and one
journal change. If a field is restored to its original bytes before commit,
there is no net change for that field.

For a single record update, `update` is a shorter form:

```dart
store.update(sensor, (writer) {
  writer.set(temperature, 43.0);
});
```

Do not return a `Future` from `transaction` or `update`. Transactions are
synchronous by design; an asynchronous result is rejected and the synchronous
prefix is rolled back.

## Read the latest committed state

```dart
final reader = store.read(sensor);
final currentTemperature = reader.get(temperature);
final currentVersion = reader.version;
```

`RecordReader` is read-only. There is no general public mutable record view;
writers are available only through `transaction` or `update`, ensuring dirty
tracking and notification semantics remain correct.

Do not retain a reader across an active transaction. A retained reader rejects
access during the transaction so synchronous code cannot inspect partially
written bytes. Read through `TransactionRecordWriter.get` inside a transaction.

## Watch only the fields a consumer needs

```dart
final subscription = store.watch(
  sensor,
  fields: temperature.mask | status.mask,
  policy: DeliveryPolicy.latest,
  listener: (change) {
    final latest = store.read(change.handle);
    print('Version: ${change.version}');
    print('Temperature: ${latest.get(temperature)}');
  },
);

// Flush latest and batched state notifications at an explicit boundary.
store.flush();
```

The listener reads the current committed state after notification. `RecordChange`
does not carry a copied record image, avoiding a per-notification record copy.
Use `fields: 0` to watch every field of the record. See
[[Transactions and Delivery]] for policy behavior and deterministic dispatch.

## Release and dispose

```dart
subscription.dispose();
store.release(sensor);
store.dispose();
```

Releasing a record invalidates its handle and automatically invalidates
subscriptions attached to that record. A later allocation may reuse the slot,
but its generation differs, so an old handle cannot access the new record.

Dispose the store when its ownership domain ends. Existing readers, writers,
and subscriptions then fail safely rather than accessing invalid memory.

## Next steps

- Read [[Core Concepts]] before designing record ownership and lifetime.
- Use [[Layouts and Typed Memory]] to choose field representations and masks.
- Use [[Transactions and Delivery]] to select notification and journal
  policies.
- In Flutter, use [[Flutter Integration]] instead of manually wiring widget
  rebuilds to core subscriptions.
