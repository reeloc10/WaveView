# Fork Notes

This repository (`reeloc10/WaveView`) is an independent fork of [jbush001/WaveView](https://github.com/jbush001/WaveView), maintained for isolated build and runtime workflows.

## Licensing

- **Repository / Upstream License:** Apache License, Version 2.0 (see `LICENSE`).
- **Original Attribution:** Original Swing/VCD waveform viewer implementation belongs to the upstream authors (`jbush001/WaveView`).
- **Fork Additions:** New build files such as `CMakeLists.txt` carry `SPDX-License-Identifier: Apache-2.0` headers (Copyright 2026 `reeloc10`).

## Changes in This Fork

- Removed the Gradle wrapper files (`gradlew`, `gradlew.bat`, `gradle/wrapper/*`).
- Added a standalone `CMakeLists.txt` (Ninja generator) that copies `src/main/resources/*.png` assets and compiles sources with `javac`.
- Normalized file permissions on resource files under `src/main/resources/` and `src/main/raw-resources/`.
- Built and executed against OpenJDK 25 inside a Fedora 45 `bubblewrap` (`bwrap`) sysroot via `build_waveview.zsh` in `fedora-setup`.

## Syncing with Upstream

This fork is not intended to track upstream pull requests or submit build-system PRs for sandboxed environments. If you pull changes from `upstream`, review and rebase/cherry-pick deliberately rather than merging blindly.

Assisted by: Gemini
