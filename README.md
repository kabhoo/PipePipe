<hr>

<p align="center">
  <img src="assets/logo.png" width="140" alt="PipePipe logo">
</p>

<h2 align="center"><b>PipePipe Enhanced</b></h2>

<p align="center">
  A personal fork of <a href="https://github.com/InfinityLoop1308/PipePipe">PipePipe</a> that adds chapter markers to the player seekbar and publishes automatic, signed builds.
</p>

<p align="center">
  <a href="https://github.com/kabhoo/PipePipe/releases/latest"><img src="https://img.shields.io/github/v/release/kabhoo/PipePipe?label=release&color=e53935" alt="Latest release"></a>
  <a href="https://github.com/kabhoo/PipePipe/actions/workflows/enhanced-release.yml"><img src="https://github.com/kabhoo/PipePipe/actions/workflows/enhanced-release.yml/badge.svg?branch=main" alt="Enhanced release workflow"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/kabhoo/PipePipe?color=blue" alt="License: GPL-3.0"></a>
</p>

<hr>

> [!IMPORTANT]
> **This is a personal fork, not official PipePipe.** It is not affiliated with or endorsed by the upstream PipePipe project or its maintainers. For the official app, source, support, and donations, use [InfinityLoop1308/PipePipe](https://github.com/InfinityLoop1308/PipePipe).

## Download

Get the latest APK from the [**Releases page**](https://github.com/kabhoo/PipePipe/releases/latest).

| ABI | Recommended for | File pattern |
| --- | --- | --- |
| `arm64-v8a` | Most modern Android phones | `PipePipe_<version>-arm64-v8a-release.apk` |
| `armeabi-v7a` | Older 32-bit ARM devices | `PipePipe_<version>-armeabi-v7a-release.apk` |
| `x86_64` | x86_64 emulators and devices | `PipePipe_<version>-x86_64-release.apk` |
| `x86` | Older x86 emulators and devices | `PipePipe_<version>-x86-release.apk` |

- Requires Android 7.0 or newer (minSdk 24).
- Installs alongside official PipePipe: package ID `InfinityLoop1309.NewPipeEnhanced.enhanced`, app name **PipePipe Enhanced**.
- Signed with a fork-specific key (alias `enhanced`), not the official PipePipe key. SHA-256 certificate fingerprint: `E2:48:63:7C:BB:74:A3:B7:A4:D0:D2:08:A8:36:70:F1:D5:6A:91:66:7E:29:AA:AD:EA:6E:02:02:D6:B3:6F:70`.
- Future Enhanced releases use the same signing key, so upgrades work normally. If Android reports a signature mismatch, uninstall the old build first; that deletes its app data.

## What this fork adds

Everything in official PipePipe, plus the changes below.

### Chapters on the seekbar

- When the current stream exposes chapter or segment metadata (for example, YouTube chapters), chapter boundaries are drawn as narrow gaps in the playback seekbar.
- Drag the seekbar to see the current chapter's title above the seek time and preview frame. A haptic tick (`CLOCK_TICK`) fires when the chapter under the thumb changes.
- SponsorBlock segment highlights keep working, because the chapter seekbar extends PipePipe's existing markable seekbar.
- On Android 8.0+ the gaps are clipped directly with `Canvas.clipOutRect`, avoiding an off-screen layer on every frame. Android 7.x falls back to a CLEAR-mode layer.

### A separate, co-installable build

- Published releases are built with `-DpackageSuffix=.enhanced`, giving the app its own package ID and the **PipePipe Enhanced** label so it can sit next to official PipePipe.
- The fork has its own signing key, stored only in GitHub Actions Secrets, and its own release tags in the form `v<upstream version>-enhanced.<n>`.

### Automated upstream sync and releases

- A scheduled workflow merges upstream PipePipe and PipePipeClient changes, builds signed per-ABI APKs, and publishes a new GitHub release when upstream ships a new stable version. It also builds on pushes to `main` and on manual runs.
- [ENHANCED.md](ENHANCED.md) documents the workflow, signing, and release process in detail.

## Repository layout

| Repository | Purpose |
| --- | --- |
| `kabhoo/PipePipe` (this repo) | Fork wrapper, documentation, release workflow, and GitHub Releases. |
| [`kabhoo/PipePipeClient`](https://github.com/kabhoo/PipePipeClient) | Android app source. Branch `dev` carries the chapter feature and package naming changes on top of upstream `dev`. |
| [`InfinityLoop1308/PipePipeExtractor`](https://github.com/InfinityLoop1308/PipePipeExtractor) | Upstream extractor, used as-is. |

Fork-only changes in this repository are limited to `README.md`, `ENHANCED.md`, and `.github/workflows/enhanced-release.yml`, plus release tags. At build time, the release workflow checks out the fork client and merges the latest upstream client before building.

The wrapper's inherited `.gitmodules`, submodule pointers, and upstream `CI` workflow still point at official PipePipeClient, so a recursive clone of this repository builds official PipePipe rather than Enhanced. To build Enhanced, use the standalone commands below.

## Building from source

You need JDK 25 and the Android SDK (the client compiles against API 37 and targets API 36). The client expects `PipePipeExtractor` as a sibling directory:

```bash
git clone --branch dev https://github.com/kabhoo/PipePipeClient.git
git clone https://github.com/InfinityLoop1308/PipePipeExtractor.git
cd PipePipeClient
./gradlew assembleDebug -DskipFormatKtlint
```

For a release-like build with the Enhanced package ID and app name:

```bash
KEY_PATH=/path/to/enhanced-release.p12 \
KEY_STORE_PASSWORD=your-store-password \
KEY_ALIAS=enhanced \
KEY_PASSWORD=your-key-password \
./gradlew assembleRelease -DpackageSuffix=.enhanced -DskipFormatKtlint
```

Without the signing environment variables, the release build is unsigned. The workflow decodes the keystore from the `ENHANCED_KEYSTORE_B64` and `ENHANCED_KEYSTORE_PASSWORD` repository secrets at build time. See [ENHANCED.md](ENHANCED.md) for details.

## Upstream PipePipe features

This fork inherits PipePipe's full feature set, including:

- YouTube, BiliBili, and NicoNico playback, plus additional services through plugins.
- SponsorBlock on YouTube and BiliBili, plus DeArrow and Return YouTube Dislike on YouTube.
- Background playback, pop-up player, downloads, and casting between PipePipe devices.
- Subscription groups, playlists, watch and search history, content filters, and scheduled backups.

See the [upstream README](https://github.com/InfinityLoop1308/PipePipe#features) for the complete list and official download options.

## Issues and contributing

This is a personal fork maintained on a best-effort basis. There is no roadmap or support guarantee.

- If a problem also happens in official PipePipe, report it to the [upstream project](https://github.com/InfinityLoop1308/PipePipe/issues).
- For fork-specific problems, contact [@kabhoo](https://github.com/kabhoo) on GitHub.
- Pull requests for fork-specific fixes are welcome. Keep them focused and avoid reformatting upstream code.

## Credits and support

PipePipe Enhanced exists because of the work of others:

- [PipePipe](https://github.com/InfinityLoop1308/PipePipe) and [PipePipeClient](https://github.com/InfinityLoop1308/PipePipeClient) by [InfinityLoop1308](https://github.com/InfinityLoop1308) and contributors.
- [NewPipe](https://github.com/TeamNewPipe/NewPipe) and [NewPipeExtractor](https://github.com/TeamNewPipe/NewPipeExtractor), the projects PipePipe was forked from. The chapter seekbar is adapted from NewPipe's `ChaptersSeekBar`.
- [PipePipeExtractor](https://github.com/InfinityLoop1308/PipePipeExtractor) for stream extraction.
- The [PipePipe wiki](https://priveetee.github.io/Docs-PipePipe) and plugin ecosystem contributors.

This fork has no donation links of its own. The Sponsor button and `.github/FUNDING.yml` are inherited from upstream and go to the PipePipe project; you can also use the links in the [official PipePipe README](https://github.com/InfinityLoop1308/PipePipe#donations).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE). PipePipe Enhanced is a modified version of PipePipe and is distributed under the same license; upstream copyright and license notices are preserved.
