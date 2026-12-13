# Hope 10.7.2

**Free, open-source mobile AI agent with built-in Linux, terminal, browser automation, and extensible tools.**

This repository builds the **universal** Hope 10.7.2 Android APK (`com.app.byokagenticchat`, versionCode 210) entirely on GitHub Actions.

## Why 10.7.2 exists

The 10.7 / 10.7.1 APKs crashed instantly on launch ("opens and quits") on some devices. Root causes fixed in 10.7.2:

1. **Universal ABIs** — 10.7.1 shipped only `arm64-v8a` + `armeabi-v7a` React Native libraries and a `libhope_llm.so` engine built for `arm64-v8a` only. On a 32-bit (`armeabi-v7a`) phone or an x86/x86_64 emulator the engine's class initializer threw `UnsatisfiedLinkError` on first touch and the app died at startup. 10.7.2 packages **armeabi-v7a + arm64-v8a + x86_64** with complete, 16 KB page-aligned engine libraries for every shipped ABI (baseline-NEON build on armv7, runtime-selected CPU variants on arm64/x86_64).
2. **Guarded engine load** — `NativeLlm` now treats a missing engine as a state (`engineAvailable = false`) and every module call answers with a clean JSON error instead of crashing.
3. **Crash diagnostics** — an uncaught-exception handler writes the full crash report to app storage, and the next launch shows it as a copyable dialog. JS render errors render through an expo-router root `ErrorBoundary` instead of quitting silently.

## How the build works

`.github/workflows/build-apk.yml` runs on every push to `main` and on manual dispatch:

1. Downloads the Hope 10.7.2 source tree (a pinned, sha256-verified tarball that includes the prebuilt engine libraries and all React Native assets).
2. Installs Node 20 + pnpm 9.12.0, JDK 17 (Temurin) and the Android SDK (API 36).
3. Runs `./gradlew :app:assembleRelease` with `reactNativeArchitectures=armeabi-v7a,arm64-v8a,x86_64`.
4. Publishes the APK (plus the full build log) to a GitHub Release on this repository.

The APK is signed with the project's checked-in debug keystore, so it installs as an update over previous Hope builds.

## Source / scripts

- `hope105-source-10.7.2.tar.gz` — the complete patched source tree (what the workflow downloads)
- The engine libraries (`libhope_llm`, `libllama`, `libggml*`) are committed prebuilts inside the source tree under `modules/hope-local-ai/android/src/main/jniLibs/<abi>/`
