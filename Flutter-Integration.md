# Flutter Integration

`pulse_slab_flutter` is the optional Flutter UI package for Pulse Slab. It
depends on and re-exports `pulse_slab`, but keeps all Flutter framework imports
outside the Dart-only core package.

Use it when a Flutter widget should observe the latest committed state of one
record without rebuilding for every source update.

## Install the adapter

Add the Flutter package to a Flutter application. It brings in a compatible
core package automatically.

```yaml
dependencies:
  pulse_slab_flutter: ^0.2.0-beta.2
```

Import one library:

```dart
import 'package:pulse_slab_flutter/pulse_slab_flutter.dart';
```

Services, command-line tools, and pure Dart isolates should normally depend on
`pulse_slab` directly. A Flutter application does not need a second explicit
dependency on the core package merely to use the public core APIs.

## UI delivery model

The core store commits state synchronously. `ReactiveRecordListenable` receives
matching committed changes through an immediate core subscription, then applies
a separate UI delivery policy. This keeps data-plane correctness independent of
the frame scheduler.

```mermaid
flowchart LR
  Input[High-rate input] --> Commit[PulseStore transaction commit]
  Commit --> Filter[Field-filtered core subscription]
  Filter --> Coalescer[ReactiveRecordListenable]
  Coalescer -->|Immediate| WidgetA[Widget rebuild]
  Coalescer -->|Frame| Frame[One Flutter frame callback]
  Coalescer -->|Manual| Flush[Explicit flush]
  Frame --> WidgetB[Widget rebuild]
  Flush --> WidgetC[Widget rebuild]
```

The UI reads the current record only when it receives a UI notification. It
does not receive a copied record for each input update.

## Build a field-filtered record widget

`ReactiveRecordBuilder` owns a `ReactiveRecordListenable` and its core store
subscription. Dispose is automatic when the widget leaves the tree.

```dart
final temperature = Float32Field('temperature');
final status = Uint16Field('status');

ReactiveRecordBuilder(
  store: store,
  handle: sensorHandle,
  fields: temperature.mask | status.mask,
  builder: (context, record) {
    final value = record.get(temperature);
    final flags = record.get(status);
    return Text('${value.toStringAsFixed(1)} C, status: $flags');
  },
)
```

The `fields` mask is the rebuild filter. A value of `0` means all fields. Use a
narrow mask whenever a widget only needs part of a record; it prevents the
widget from rebuilding when another selected record field changes.

For example, a temperature-only tile should use `temperature.mask`, while a
tile that displays temperature and status should use
`temperature.mask | status.mask`. The source store performs the primary filter
before the Flutter adapter does any UI work.

## Select a Flutter delivery policy

`ReactiveRecordBuilder.deliveryPolicy` and `ReactiveRecordListenable.policy`
accept the following values:

| Policy                            | Delivery behavior                                                                                      | Suitable use                                                         |
| --------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| `FlutterDeliveryPolicy.frame`     | Retains compatible changes and notifies at most once per scheduled Flutter frame. This is the default. | Live dashboards, telemetry, animations, and ordinary UI state.       |
| `FlutterDeliveryPolicy.immediate` | Notifies synchronously for every accepted core change.                                                 | Small, low-rate views where synchronous visibility is required.      |
| `FlutterDeliveryPolicy.manual`    | Retains compatible changes until `flush()` is called.                                                  | Deterministic widget tests and an externally controlled render loop. |

Frame coalescing is intentionally about replaceable state. It means a widget
can see the most recent state for its selected fields, while intermediate state
observations between frames may be merged. It must not be used as a transport
for lossless domain events.

## Use a listenable directly

Use `ReactiveRecordListenable` when a screen needs custom ownership, explicit
manual flushing, or a UI primitive other than `ReactiveRecordBuilder`.

```dart
late final ReactiveRecordListenable sensorListenable;

@override
void initState() {
  super.initState();
  sensorListenable = ReactiveRecordListenable(
    store: store,
    handle: sensorHandle,
    fields: temperature.mask,
    policy: FlutterDeliveryPolicy.manual,
  );
  sensorListenable.addListener(_onSensorChanged);
}

void _onSensorChanged() {
  setState(() {});
}

void onRenderBoundary() {
  sensorListenable.flush();
}

@override
void dispose() {
  sensorListenable
    ..removeListener(_onSensorChanged)
    ..dispose();
  super.dispose();
}
```

The listenable exposes useful counters for diagnostics:

- `acceptedChanges`: matching committed core changes it accepted.
- `coalescedChanges`: accepted changes merged into a pending UI notification.
- `deliveredNotifications`: UI notifications actually delivered.
- `pendingFieldMask` and `lastDeliveredFieldMask`: the accumulated and most
  recently delivered dirty masks.

Do not create a new listenable in `build`. Create it during state setup,
subscribe once, and dispose it with the owning widget or controller.

## Record release and unavailable state

A record release invalidates its handle. The adapter schedules a UI
notification so an owning widget can show a defined unavailable state rather
than silently reading a replacement slot.

```dart
ReactiveRecordBuilder(
  store: store,
  handle: sensorHandle,
  fields: temperature.mask,
  unavailableBuilder: (context, error) {
    return const Text('Sensor is no longer available');
  },
  builder: (context, record) {
    return Text(record.get(temperature).toStringAsFixed(1));
  },
)
```

Without `unavailableBuilder`, the original stale-handle read error is rethrown.
That default is useful during development because an unexpected lifetime error
should remain visible. An unavailable builder is appropriate when removal is a
normal part of the screen's lifecycle.

## Rebuild and lifecycle rules

Follow these rules to preserve the adapter's low-overhead behavior:

1. Create layouts and field descriptors once, outside `build`.
2. Allocate records and create long-lived store owners in a controller, state
   object, or application service rather than in a widget build method.
3. Use the smallest field mask that satisfies the widget.
4. Read `RecordReader` values in the builder and keep expensive formatting or
   transformation outside high-frequency rebuild paths when possible.
5. Use `FlutterDeliveryPolicy.frame` for rapidly changing visible state.
6. Dispose a direct `ReactiveRecordListenable`; `ReactiveRecordBuilder` does
   this itself.
7. Never retain a `RecordReader` through an active store transaction. Read it
   after a committed UI notification instead.

Updating a builder's `store`, `handle`, `fields`, or `deliveryPolicy` causes it
to dispose its previous listenable and bind a new one. This makes ordinary
widget configuration changes lifecycle-safe.

## Test frame coalescing deterministically

Use manual delivery for tests that should not depend on a frame clock:

```dart
final listenable = ReactiveRecordListenable(
  store: store,
  handle: sensorHandle,
  fields: temperature.mask,
  policy: FlutterDeliveryPolicy.manual,
);

var notifications = 0;
listenable.addListener(() => notifications++);

store.update(sensorHandle, (writer) => writer.set(temperature, 21.0));
store.update(sensorHandle, (writer) => writer.set(temperature, 22.0));

expect(notifications, 0);
expect(listenable.flush(), isTrue);
expect(notifications, 1);
expect(listenable.value.get(temperature), 22.0);

listenable.dispose();
```

The test proves the intended separation: both writes commit into the data
plane, while the UI plane receives one explicit delivery of the latest state.

## Explore the telemetry application

The standalone Flutter application under
`packages/pulse_slab_flutter/example` is a visual load-test environment. It
simulates 24 records at configurable rates from 200 to 1,000,000 updates per
second and makes the gap between processed inputs and UI deliveries visible.

```powershell
cd packages/pulse_slab_flutter/example
flutter run --profile
```

See [[Telemetry Example]] for the metric definitions, load controls, and how
to interpret intentional simulation drops and journal utilization.

## Related pages

- [[Getting Started]] explains how to create the core store and record.
- [[Transactions and Delivery]] covers the core delivery policies and journal.
- [[Telemetry Example]] documents the bundled Flutter load test.
- [[Performance and Benchmarking]] explains how to profile a real Flutter
  workload rather than relying on a theoretical speed claim.
