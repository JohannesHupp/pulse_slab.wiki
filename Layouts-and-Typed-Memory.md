# Layouts and Typed Memory

A **RecordLayout** defines the byte-level format for one family of records.
It is created during setup, not in a hot update loop. The layout binds each
field descriptor exactly once, resolves every field offset, and calculates the
final aligned record size. Later reads and writes use the descriptor directly;
they do not look up field names.

## Define fields once

Create field descriptors as long-lived values, then add them to exactly one
layout:

```dart
import 'dart:typed_data';

import 'package:pulse_slab/pulse_slab.dart';

final timestamp = Float64Field('timestamp');
final temperature = Float32Field('temperature');
final status = Uint16Field('status');
final online = BoolField('online');

final sensorLayout = RecordLayout(
  name: 'SensorState',
  fields: <Field<Object?>>[
    timestamp,
    temperature,
    status,
    online,
  ],
);
```

The same descriptor instance is used for all accesses:

```dart
store.update(handle, (writer) {
  writer.set(temperature, 42.5);
  writer.set(status, 0x02);
});

final reader = store.read(handle);
final double value = reader.get(temperature);
```

A string field name is primarily a diagnostic and documentation aid. It is not
part of hot-path addressing. Once bound, a field has an **index**, **offset**,
**alignment**, and **mask** that can be read from the descriptor.

## Supported field types

The core package uses **dart:typed_data** for numeric record storage. It
supports the following built-in field descriptors.

| Field type          | Dart value type | Bytes | Natural alignment | Notes                                                |
| ------------------- | --------------- | ----: | ----------------: | ---------------------------------------------------- |
| **Int8Field**       | int             |     1 |                 1 | Signed 8-bit integer.                                |
| **Uint8Field**      | int             |     1 |                 1 | Unsigned 8-bit integer.                              |
| **Int16Field**      | int             |     2 |                 2 | Signed 16-bit integer.                               |
| **Uint16Field**     | int             |     2 |                 2 | Unsigned 16-bit integer.                             |
| **Int32Field**      | int             |     4 |                 4 | Signed 32-bit integer.                               |
| **Uint32Field**     | int             |     4 |                 4 | Unsigned 32-bit integer.                             |
| **Int64Field**      | int             |     8 |                 8 | Signed 64-bit integer bit pattern.                   |
| **Uint64Field**     | int             |     8 |                 8 | Unsigned 64-bit bit pattern; see the web note below. |
| **Float32Field**    | double          |     4 |                 4 | IEEE 754 single precision.                           |
| **Float64Field**    | double          |     8 |                 8 | IEEE 754 double precision.                           |
| **BoolField**       | bool            |     1 |                 1 | Encoded as zero for false and one for true.          |
| **BytesField**      | Uint8List       | fixed |                 1 | Fixed-width byte value.                              |
| **FixedBytesField** | Uint8List       | fixed |                 1 | Descriptive alias for **BytesField**.                |

Integer fields validate their ranges before encoding. A byte field requires an
input list with exactly its configured length. These are runtime validations,
not assertion-only checks.

## Offset calculation and alignment

Fields are considered in the order supplied to **RecordLayout**. For a field
without an explicit offset, the layout advances the current cursor to the next
multiple of that field's alignment. The final record size is rounded up to the
layout alignment, leaving trailing padding when necessary.

For the sensor layout above, the default placement is:

| Field            | Offset | Bytes | Explanation                                       |
| ---------------- | -----: | ----: | ------------------------------------------------- |
| **timestamp**    |      0 |     8 | Starts at an 8-byte boundary.                     |
| **temperature**  |      8 |     4 | The cursor is already aligned to 4 bytes.         |
| **status**       |     12 |     2 | The cursor is already aligned to 2 bytes.         |
| **online**       |     14 |     1 | A Boolean has 1-byte alignment.                   |
| trailing padding |     15 |     1 | Rounds the record to its 8-byte layout alignment. |

The resulting **sizeInBytes** is 16 and **alignment** is 8.

Inspecting the resolved values is useful in tests and setup diagnostics:

```dart
print(sensorLayout.sizeInBytes);
print(sensorLayout.alignment);
print(temperature.offset);
print(temperature.mask);
```

### Explicit positions

An explicit **byteOffset** gives a field a fixed position. It is useful for a
wire-compatible record format or an external binary schema.

```dart
final kind = Uint16Field('kind', byteOffset: 0);
final reading = Float32Field('reading', byteOffset: 4);

final wireLayout = RecordLayout(
  name: 'WireSample',
  byteOrder: Endian.little,
  alignment: 4,
  fields: <Field<Object?>>[kind, reading],
);
```

In this example, bytes 2 and 3 are deliberate padding. Explicit offsets must:

- Be non-negative and within the portable typed-data range.
- Be aligned to the field's selected alignment.
- Appear in non-overlapping, increasing order in the layout field list.
- Leave a positive, valid byte extent for every field.

A field can also select a power-of-two **alignment**. A layout-level
**alignment** may raise the final record alignment, but it cannot be smaller
than the greatest field alignment. The package rejects invalid powers of two,
overlap, duplicate field names, duplicate descriptor instances, empty layouts,
and fields already bound to another layout.

## Byte order

**RecordLayout.byteOrder** controls encoding for multi-byte scalar fields. It
defaults to **Endian.host**. Use an explicit value for persistent data, network
payloads, file formats, or any other representation that crosses machine
boundaries.

```dart
final protocolLayout = RecordLayout(
  name: 'ProtocolFrame',
  byteOrder: Endian.big,
  fields: <Field<Object?>>[
    Uint16Field('messageType'),
    Uint32Field('sequence'),
    Float32Field('payload'),
  ],
);
```

Byte order does not affect one-byte fields, including **BoolField** and fixed
byte fields. It also does not alter field placement; alignment and offsets are
layout decisions independent of endianness.

## Dirty masks and selected fields

Every field bound to a layout receives one stable mask bit:

```dart
final FieldMask telemetryFields = temperature.mask | status.mask;

final FieldMask theSameMask = sensorLayout.maskFor(
  <Field<Object?>>[temperature, status],
);
```

The layout accepts at most **31 fields**. This limit keeps mask operations
portable on Dart VM and JavaScript targets, where JavaScript bitwise operators
use signed 32-bit semantics. The sign bit is deliberately not used.

Pass a combined mask to **PulseStore.watch** to route only relevant changes.
A mask of zero means all fields. The store validates that a nonzero subscription
mask contains only bits owned by the record's layout.

## Fixed byte fields and zero-copy reads

Use a fixed byte field when a record owns a small, known-width binary value:

```dart
final macAddress = FixedBytesField('macAddress', 6);
final frameLayout = RecordLayout(
  name: 'DeviceIdentity',
  fields: <Field<Object?>>[macAddress],
);

final handle = store.allocate(frameLayout);

store.update(handle, (writer) {
  writer.set(macAddress, Uint8List.fromList(<int>[0, 1, 2, 3, 4, 5]));
});
```

Calling **RecordReader.get** for a byte field returns a defensive **Uint8List**
copy. That preserves the reader/writer boundary: mutating the returned list
cannot mutate the store.

For a read-only, zero-copy inspection path, use **RecordReader.bytesView**:

```dart
final reader = store.read(handle);
final ByteView address = reader.bytesView(macAddress);

for (var index = 0; index < address.length; index++) {
  print(address[index]);
}
```

**ByteView** is intentionally not a mutable **Uint8List**. It provides indexed
reads and **toUint8List** when an owned copy is actually needed. The view
revalidates its record when it is used and is valid only while the record is
live. Do not retain it across record release or store disposal.

## Equality and encoding details

A writer marks a field changed only when its encoded bytes differ. This avoids
a notification for an ordinary equal-value write. Floating-point fields compare
their encoded representation, rather than relying only on Dart floating-point
equality, so their change behavior follows the stored data exactly. Byte fields
compare their fixed-width contents.

This is intentional for a data plane: the dirty mask describes a change in the
stored record representation, not an application-level semantic equivalence
relation. If a domain needs a different normalization rule, apply it before
calling **set**, or implement a carefully tested custom **Field** type.

## Web and 64-bit values

Dart code compiled to JavaScript cannot represent every 64-bit integer exactly
as a JavaScript number. **Int64Field** and **Uint64Field** are therefore most
appropriate for full-width values on native Dart targets. For a portable
full-width identifier or counter in a Flutter web application, store its eight
bytes in a **FixedBytesField** and perform any **BigInt** or decimal conversion
at an application boundary.

On native Dart, **Uint64Field** preserves all eight raw bytes but returns the
value as a signed int bit pattern. A value with its high bit set is therefore
observed as a negative Dart integer. Convert at the boundary if a human-facing
unsigned representation is needed.

## Layout design checklist

Before allocating records, confirm the following:

1. Fields are created once and retained as stable descriptors.
2. Field order, offsets, alignment, and byte order match any external binary
   schema.
3. The layout has no more than 31 independently tracked fields.
4. Each record is small enough that **sizeInBytes multiplied by
   segmentCapacity** is practical for the target device.
5. Byte fields have fixed, intentional lengths.
6. A web target does not depend on exact arithmetic for arbitrary 64-bit
   integer values.

Continue with [[Core Concepts]] for lifetime rules or
[[Transactions and Delivery]] for dirty masks at commit time.
