# Package Boundaries and Installation

Pulse Slab is intentionally delivered as two independently publishable
packages. Choose the smallest package that fits the runtime boundary instead
of adding Flutter to a service or rebuilding a Flutter adapter in every app.

## Choose the package

| Your runtime and need                                                                       | Install                      |
| ------------------------------------------------------------------------------------------- | ---------------------------- |
| Dart command-line tool, service, background owner, simulation, or decoder                   | `pulse_slab`                 |
| Flutter UI that needs core storage plus frame-coalesced widgets/listenables                 | `pulse_slab_flutter`         |
| Flutter application that uses only its own presentation layer and has no Pulse Slab records | Neither package is required. |

`pulse_slab_flutter` has a hosted dependency on `pulse_slab` and re-exports
the core public API. In most Flutter apps, add only the Flutter package. Add
the core package directly only when you have a deliberate dependency-management
reason.

## Core package

```yaml
dependencies:
  pulse_slab: ^0.2.0-beta.2
```

```dart
import 'package:pulse_slab/pulse_slab.dart';
```

The core package depends on the Dart SDK only. It contains layouts, typed-memory
segments, handles, readers, transactions, change journals, subscriptions,
delivery policies, exceptions, and the byte-batch worker.

## Flutter package

```yaml
dependencies:
  pulse_slab_flutter: ^0.2.0-beta.2
```

```dart
import 'package:pulse_slab_flutter/pulse_slab_flutter.dart';
```

The Flutter package contains `FrameCoalescingNotifier`,
`ReactiveRecordListenable`, and `ReactiveRecordBuilder`. Its public import also
makes all core public types available. It does not make Flutter a dependency of
the pure Dart package.

## Version compatibility

Use compatible published versions. The Flutter package declares a normal hosted
dependency on the core package and its release workflow waits for the required
core version to appear on pub.dev before publishing the adapter.

During the current prerelease period, use the complete prerelease identifier,
such as `0.2.0-beta.2`, rather than assuming a stable `0.2.0` exists. Once a
stable release is available, follow the normal semantic version constraints
shown on pub.dev.

Do not modify a version that has already been published. A changed package must
receive a new semantic version and changelog entry before a release merge.

## Local workspace development

The repository is a Dart Pub workspace. Resolve it once from the repository
root:

```powershell
dart pub get
dart pub workspace list
```

The workspace resolves the local core and Flutter package together without
publishing either one. The Flutter telemetry application stays separate under
`packages/pulse_slab_flutter/example`; it is not added to either public package
API and is excluded from publication archives.

## Runtime boundaries

```mermaid
flowchart LR
  Core[pulse_slab\nDart-only state owner] --> Adapter[pulse_slab_flutter\nFlutter adapter]
  Adapter --> UI[Flutter widgets]
  Core --> Service[Dart service or command-line application]
```

The core store is single-isolate and single-writer. A Flutter adapter observes
the store in the UI isolate; it is not a shared-memory bridge. For background
byte processing, use the explicit `ByteBatchWorker` contract described in
[[Workers and Isolates]].

## Next steps

- Follow [[Getting Started]] for a complete first-record flow.
- Read [[Core Concepts]] for ownership and record lifetime.
- Read [[Flutter Integration]] before wiring widgets to high-rate state.
- Use [[API Reference]] for the supported import surface.
