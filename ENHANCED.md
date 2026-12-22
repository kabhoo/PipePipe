# PipePipe Enhanced — technical notes

This document covers how the fork is put together, how releases are built and signed, and how to reproduce a build locally. For downloads and a feature overview, start with [README.md](README.md).

PipePipe Enhanced is a personal fork of [PipePipe](https://github.com/InfinityLoop1308/PipePipe) that adds chapter markers and chapter titles to the playback seekbar and publishes signed rebuilds of official PipePipe releases on a daily schedule and on demand. It is not affiliated with or endorsed by the upstream project.

## What is different from official PipePipe

- **Chapters on the seekbar** — chapter boundaries appear as narrow gaps in the playback seekbar when the stream provides chapter/segment metadata.
- **Chapter title while scrubbing** — dragging the seekbar shows the current chapter's name above the time and preview frame, with a haptic tick (`CLOCK_TICK`) when the chapter under the thumb changes.
- **Smooth fullscreen transitions** — on Android 8.0+ the gaps are clipped with `Canvas.clipOutRect` instead of allocating an off-screen layer on every frame. Android 7.x falls back to a CLEAR-mode layer.
- **Co-installable** — release builds made with `-DpackageSuffix=.enhanced` (all published releases) use package ID `InfinityLoop1309.NewPipeEnhanced.enhanced` and the app name "PipePipe Enhanced", so they sit alongside official PipePipe (and older `.debug` installs) without overwriting them. A plain `assembleRelease` without the property uses the upstream package ID and name.
- **Automatic signed releases** — upstream changes are merged and per-ABI APKs are built and published on a daily schedule, on pushes to `main`, and on manual dispatch, as described below.

## Repository layout

- This repository is the wrapper/build repository. Upstream files are kept untouched except for `README.md` (the fork landing page) and the fork-only additions `ENHANCED.md` and `.github/workflows/enhanced-release.yml`.
- The inherited `.gitmodules`, submodule pointers, and upstream `ci.yml` still point at official PipePipeClient and PipePipeExtractor. The release workflow ignores them for the app build: it clones `kabhoo/PipePipeClient` directly and only initializes the `PipePipeExtractor` submodule.
- App source lives in [kabhoo/PipePipeClient](https://github.com/kabhoo/PipePipeClient) on branch `dev`, which carries the chapter feature and package naming changes on top of upstream `InfinityLoop1308/PipePipeClient dev`.
- **There is no `signing/` directory in this repository.** The release key lives only as GitHub Actions Secrets (`ENHANCED_KEYSTORE_B64`, `ENHANCED_KEYSTORE_PASSWORD`).

## Automation — `enhanced-release.yml`

Runs daily at 03:17 UTC, on pushes to `main` (ignoring `**/*.md`, `LICENSE`, `.github/**`, `fastlane/**`, `assets/**`, `release.sh`, `.gitmodules`, `PipePipe.wiki`, `PipePipeClient`, and `PipePipeExtractor`), and on manual `workflow_dispatch`. Runs are serialized via the `enhanced-release` concurrency group. Because `.github/**` is ignored, edits to the workflow file itself need a manual dispatch to take effect.

1. **Sync** — merges `InfinityLoop1308/PipePipe main` into fork `main` and pushes if it moved.
2. **Decide** — on `schedule`, builds only when the latest upstream stable release tag has no `v<upstream version>-enhanced.<n>` release yet; on `push` or `workflow_dispatch`, always builds.
3. **Prepare client** — checks out `kabhoo/PipePipeClient dev` (recording its commit before any merge) and merges the latest `InfinityLoop1308/PipePipeClient dev` before building, so released upstream code is included even if the client fork sync has not run yet.
4. **Build** — `./gradlew assembleRelease -DpackageSuffix=.enhanced` with the dedicated signing key from GitHub Actions Secrets. The decoded keystore lives only in `$RUNNER_TEMP` during the job and is removed with `if: always()`.
5. **Publish** — creates a GitHub release `v<upstream version>-enhanced.<n>` (incrementing `n` for each rebuild of the same upstream release) with per-ABI release APKs, then deletes the legacy `ci-build` pre-release if it still exists.

Pushes to the client fork do not trigger this workflow. A client-only change is released on the next manual dispatch, the next push to `main` that is not ignored, or the next upstream release.

If an upstream merge conflicts, the workflow fails with a clear error instead of force-pushing. Resolve the conflict in the fork and push again.

### Client sync workflow

The client fork also contains `.github/workflows/sync-upstream.yml`, scheduled daily at 02:23 UTC (and on manual `workflow_dispatch`), to merge `InfinityLoop1308/PipePipeClient dev` into the fork's `dev` branch. Scheduled workflows on forks must be enabled in the repository's Actions settings; until then, sync manually. The client `dev` branch currently includes upstream through v5.7.1. The workflow is optional for releases because the release workflow merges upstream client changes at build time.

## Releases

- Tags look like `v5.7.1-enhanced.1`, `v5.7.1-enhanced.2`, and so on, where the version is the upstream PipePipe release tag. A new upstream version starts a new series.
- Assets are split per ABI: `PipePipe_<version>-<abi>-release.apk` — use `arm64-v8a` for most modern phones.
- Release APKs are minified release builds signed with a fork-specific key stored in GitHub Actions Secrets (alias `enhanced`). This key is not affiliated with official PipePipe; future updates need the same key, which the workflow preserves.
- Release notes link the upstream tag, the client fork commit (before the local upstream merge), the upstream client commit included in the build, and the feature and signing notes.
- Published release builds install alongside official PipePipe (package ID `InfinityLoop1309.NewPipeEnhanced.enhanced`). Upgrades require the same signing key; if Android reports a signature mismatch, uninstall the old build first (this deletes its app data).
- SHA-256 of the signing certificate: `E2:48:63:7C:BB:74:A3:B7:A4:D0:D2:08:A8:36:70:F1:D5:6A:91:66:7E:29:AA:AD:EA:6E:02:02:D6:B3:6F:70`.

## Building locally

Requirements: JDK 25 and the Android SDK (the client compiles against API 37 and targets API 36). `PipePipeClient` expects `PipePipeExtractor` as a sibling directory because `settings.gradle` uses `includeBuild('../PipePipeExtractor')`.

```bash
git clone --branch dev https://github.com/kabhoo/PipePipeClient.git
git clone https://github.com/InfinityLoop1308/PipePipeExtractor.git
cd PipePipeClient
./gradlew assembleDebug -DskipFormatKtlint
```

The debug build uses package ID `InfinityLoop1309.NewPipeEnhanced.debug` and app name "PipePipe Debug".

For a release-like build with the Enhanced package ID and app name:

```bash
KEY_PATH=/path/to/enhanced-release.p12 \
KEY_STORE_PASSWORD=your-store-password \
KEY_ALIAS=enhanced \
KEY_PASSWORD=your-key-password \
./gradlew assembleRelease -DpackageSuffix=.enhanced -DskipFormatKtlint
```

Without the signing environment variables, the release build is unsigned. The workflow decodes the keystore from the `ENHANCED_KEYSTORE_B64` secret and signs with the `ENHANCED_KEYSTORE_PASSWORD` secret.

## Troubleshooting

- **Release workflow fails while syncing `main` or preparing the client** — an upstream change conflicted with the fork. Resolve the merge locally, commit it, and push; do not force-push.
- **Scheduled run did not create a release** — the schedule only builds when the latest upstream stable release has no matching enhanced release. Use `workflow_dispatch` to rebuild the current upstream version, including after client-only changes.
- **Release workflow fails at signing** — one of the `ENHANCED_KEYSTORE_B64` or `ENHANCED_KEYSTORE_PASSWORD` secrets is missing or invalid; the validation step reports which one.
- **Android refuses to install over an existing build** — the old build was signed with a different key. Uninstall it first; this deletes its app data.
- **The client sync workflow did not run** — enable GitHub Actions for the client fork or trigger it manually. Release builds still merge upstream client changes at build time.
