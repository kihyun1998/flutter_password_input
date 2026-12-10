# release

## What it is
Shipping to pub.dev: the version, SDK and dependency floors, the CHANGELOG and
README, what goes in the archive, and the dependency upgrades that drive most
releases.

## Governing decisions
**None.**

## Design model
- **Archive contents:** a present `.pubignore` disables pub's git-based listing,
  so `.gitignore` stops applying. `coverage/lcov.info` shipped for that reason
  until 305e7d3; any directory CI or a local run creates must be listed in
  `.pubignore` itself. `build/` is listed because `.gitignore` excludes only the
  root `/build/`, not `example/build/`.
- **Floors:** Flutter `>=3.32.0` / Dart `>=3.8.0` because `just_tooltip` 0.5.0
  positions through `OverlayPortal.overlayChildLayoutBuilder` (0.6.0 `pubspec.yaml`
  states the same floor; maintainer, 2026-10-26). The earlier reasons are now
  subsumed: Dart 3.4 for `flutter_ime` 3.0.0's `NativeCallable.keepIsolateAlive`
  (a27fa38), Flutter 3.13 for `just_tooltip` 0.4.2's `RenderObject.parent` walk
  (8375aa0). README "Requirements" gives the reason to consumers. Raising a floor
  is breaking for consumers. The Dart 3.8 language version changes `dart format`
  output (tall style), so a floor rise past 3.7 lands with a style-only
  reformat commit.
- **Dependency upgrades:** read the new version's real source, not its
  CHANGELOG — `just_tooltip` 0.3.0 and 0.4.0 were consecutive breaking
  migrations (e143183, 74637ef). See [`docs/agents/thegraph.md`](../../agents/thegraph.md) References.
- **Release bar:** before a release, run `pub-ready`. An unpublished tag may
  move (theflow.md Step 7, maintainer, 2026-07-13). A tag push starts the
  publish, so a pushed tag moves only after its run is rejected at the approval.
- **A tag push publishes.** `.github/workflows/publish.yml` calls `dart-lang/setup-dart`'s reusable `publish.yml@v1` on a `v<major>.<minor>.<patch>` tag: a dry-run, the archive, then the publish in the `pub.dev` GitHub environment, which waits for the maintainer's approval. pub.dev accepts it only because its admin page names this repository, the tag pattern `v{{version}}` and that environment, so the tag must equal `pubspec.yaml`'s `version` (dart.dev *Automated publishing*, 2026-11-18). It installs the latest stable Flutter, not CI's pinned `FLUTTER_VERSION`. A manual run (`workflow_dispatch`) builds and checks the archive without publishing (`test-run`).

## Code
- `pubspec.yaml`, `.pubignore`, `CHANGELOG.md`, `README.md`, `LICENSE`
- `.github/workflows/publish.yml`

## Reference behaviour
- `just_tooltip` 0.6.0 `pubspec.yaml` (`flutter: ">=3.32.0"`) and `lib/src/just_tooltip.dart` — `overlayChildLayoutBuilder`, behind the Flutter floor.
- `flutter_ime` 3.0.0 — CHANGELOG 0.7.0 records its API as unchanged from 2.x.

## Cross-cutting invariants
**None.**

## Blast radius
- [warning-tooltip-mode](warning-tooltip-mode.md) — the `just_tooltip` surface breaks first on a bump.
- [keyboard-integration](keyboard-integration.md) — tests import `flutter_ime`'s `src/`, which a bump can move.
- [example-app](example-app.md) — its committed lockfile must follow a bump.
- [public-surface](public-surface.md) — re-exported `just_tooltip` enums make an upstream enum change ours.

## Known holes / open
**None.**
