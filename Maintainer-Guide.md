# Maintainer Guide

This page describes how to develop, verify, publish, and recover releases for
the two Pulse Slab packages. It is intended for repository maintainers rather
than application users.

## Repository and package boundaries

The repository is a Dart Pub workspace. It contains two independently
publishable packages:

| Package                       | Purpose                            | Release dependency                             |
| ----------------------------- | ---------------------------------- | ---------------------------------------------- |
| `packages/pulse_slab`         | Pure Dart typed-memory data plane. | Dart SDK only.                                 |
| `packages/pulse_slab_flutter` | Flutter UI adapter and example.    | Flutter plus a hosted `pulse_slab` dependency. |

The telemetry application under `packages/pulse_slab_flutter/example` is an
application, not a package release artifact. The CI publication snapshot and
the package `.pubignore` rules exclude examples from pub.dev archives.

Resolve the workspace at the repository root before working in an individual
package:

```powershell
dart pub get
dart pub workspace list
```

The workspace requires Dart 3.6 or later. Flutter commands use the stable
Flutter SDK selected by CI.

## Branch policy

```mermaid
flowchart LR
  Feature[feature/short-description] --> Integration[integration]
  Integration --> Main[main]
  Main --> Tags[Package release tags]
  Tags --> Pub[pub.dev trusted publishing]
  Pub --> Release[GitHub Release]
```

- `integration` is the default branch for accepted development work.
- `main` is the protected release branch.
- Start normal work from `feature/<short-description>` and merge it into
  `integration` through the protected-branch process.
- Merge a verified release candidate from `integration` into `main` only when
  its package version and changelog are ready to publish.

Both protected branches should normally prevent direct pushes. If a maintainer
uses a permitted bypass or makes a main-only hotfix, merge `main` back into
`integration` afterward so future work has the release commit, tags, and
metadata in its ancestry.

## Required local verification

Run the relevant checks before opening or merging a pull request. The
repository workflow runs equivalent checks on every branch and pull request.

```powershell
dart pub get

Push-Location packages/pulse_slab
dart format --output=none --set-exit-if-changed .
dart analyze
dart test
dart test -p chrome test/web_portability_test.dart
dart pub publish --dry-run
Pop-Location

Push-Location packages/pulse_slab_flutter
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
dart pub publish --dry-run
Pop-Location

Push-Location packages/pulse_slab_flutter/example
dart format --output=none --set-exit-if-changed lib test
flutter analyze
flutter test
Pop-Location
```

For a performance-sensitive change, run the benchmark as a regression signal:

```powershell
Push-Location packages/pulse_slab
dart run benchmark/pulse_slab_benchmark.dart
Pop-Location
```

Benchmark output is machine- and workload-specific. Do not turn one local
number into a general package performance claim.

## Continuous integration

Every push, pull request, and manual verification run performs these stages in
order:

1. Core unit and integration tests, including the Chrome portability test.
2. Flutter adapter unit and widget tests.
3. Flutter telemetry example integration tests and a web build.
4. LCOV collection for both publishable packages.
5. A compact per-package coverage table in the GitHub Actions summary and raw
   coverage files as an artifact.
6. An isolated `publish/` artifact containing exactly the two packages, with
   their examples excluded.

Coverage is a review and trend signal, not an arbitrary merge threshold. The
summary can show `N/A` for branch coverage when Dart or Flutter does not
produce branch records in the LCOV output.

To create the same publication snapshot locally:

```powershell
dart tools/prepare_publish_packages.dart
Push-Location publish
dart pub get
dart pub workspace list
Pop-Location
```

The generated `publish/` directory is ignored by Git. Remove it with:

```powershell
dart tools/prepare_publish_packages.dart --clean
```

## Release preparation

Before a release merge to `main`:

1. Choose a new semantic version for every package whose source changes.
2. Update the matching `pubspec.yaml` and add an exact `## <version>` heading
   to that package's `CHANGELOG.md`.
3. Keep the Flutter adapter's hosted lower-bound dependency compatible with
   the core package that will be published.
4. Run the local verification commands and review the publication snapshot.
5. Merge the verified release change to `main`.

Published pub.dev versions are immutable. Never modify, reuse, or attempt to
republish a version that is already present on pub.dev; release a new version
instead.

The project currently uses numbered prereleases while it is below the first
stable release, for example `0.2.0-beta.2`. The first stable release is
`1.0.0` without a prerelease suffix. A later prerelease must use a subsequent
semantic version such as `1.1.0-beta.1`, not alter `1.0.0`.

## Automated publication sequence

A successful push to `main` that changes a publishable package is a release
operation. CI first verifies the source and validates a detached publication
archive. The release job then creates missing package-specific tags:

| Package              | Tag format                      |
| -------------------- | ------------------------------- |
| `pulse_slab`         | `pulse_slab-v<version>`         |
| `pulse_slab_flutter` | `pulse_slab_flutter-v<version>` |

Tag-triggered GitHub Actions workflows use pub.dev trusted publishing. The
core package publishes first; the Flutter adapter waits until the required core
version is visible on pub.dev. After a successful package upload, the workflow
creates an idempotent GitHub Release for the same package tag. Semantic
prereleases are marked as GitHub prereleases; stable versions are regular
releases.

The historical repository-wide `0.1.0-alpha` tag is intentionally preserved,
but it is not a package publication tag. It does not replace either
package-specific tag.

## One-time GitHub and pub.dev setup

Trusted publishing needs one-time configuration for each package:

1. The first version of each package must have been published manually, so
   pub.dev has a package record to configure.
2. In each package's pub.dev settings, authorize this repository and configure
   its exact package tag pattern:

   | Package              | Authorized tag pattern            |
   | -------------------- | --------------------------------- |
   | `pulse_slab`         | `pulse_slab-v{{version}}`         |
   | `pulse_slab_flutter` | `pulse_slab_flutter-v{{version}}` |

3. Create the protected GitHub Actions environment named `pub-dev`. Permit
   `main`, `pulse_slab-v*`, and `pulse_slab_flutter-v*` if deployment rules
   restrict branches and tags.
4. Add the `RELEASE_TAG_TOKEN` environment secret. It must be a fine-grained
   personal access token or GitHub App token with repository contents write
   permission, so tags created by the release job trigger a second workflow.
5. Keep `id-token: write` in the publishing workflow. GitHub OIDC supplies
   the short-lived identity used by pub.dev; no long-lived pub.dev API token
   should be stored in GitHub.

## Recovery and backfill

The release jobs are designed to be idempotent:

- If a package tag already exists, release-tag creation leaves it unchanged.
- If pub.dev publication succeeded but GitHub Release creation failed, rerun
  only the failed GitHub Release job when GitHub offers that action.
- Use the **Backfill GitHub package releases** workflow on `main` for tags
  created before automatic GitHub Releases were available. Provide one or more
  package tags separated by commas or whitespace. The workflow creates only
  missing GitHub Releases and never republishes to pub.dev.
- If pub.dev rejected an upload, fix the new release version and metadata,
  then publish a new version. Do not move an existing immutable tag to a new
  commit.

Consult `docs/releasing.md` for the source-of-truth operational detail and
[[Troubleshooting and FAQ]] for common publishing failures.
