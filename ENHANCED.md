# PipePipe Enhanced

Personal fork of [PipePipe](https://github.com/InfinityLoop1308/PipePipe) with YouTube chapters on the playback seekbar.

## Features

- **Chapters on the seekbar** — chapter boundaries appear as narrow gaps in the seekbar track.
- **Chapter title while scrubbing** — dragging the seekbar shows the current chapter's name above the time and preview thumbnail, and ticks haptically when crossing into a new chapter.
- **No extra off-screen layer** — gap rendering uses canvas clipping on Android 8+ so fullscreen transitions stay smooth.

## Layout

- App changes live in [kabhoo/PipePipeClient](https://github.com/kabhoo/PipePipeClient) on branch `dev`.
- CI checks out that branch and builds debug APKs on every push to `main`.

## APK

The latest arm64 debug build is attached to the rolling prerelease: [ci-build](../../releases/tag/ci-build).

Install it alongside official PipePipe only after uninstalling the official build (same package ID, different signing key). Export a backup first if you want to keep your data.
