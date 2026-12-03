# Build from source

## What you need

- Rust (stable, MSVC toolchain) and Visual Studio Build Tools 2022 with the Windows SDK
- Node.js and npm (for the Tauri command-line tool)
- Android SDK (platform 35, build-tools 35)
- JDK 21 and Gradle 8.14 (the Gradle wrapper downloads Gradle by itself)

The Kotlin compiler inside Gradle 8.14.8 cannot read four-part Java version numbers such as `25.0.4.1`. Point `JAVA_HOME` to a JDK 21 installation. Gradle can also download one into `~/.gradle/jdks`.

## Build and test

```bash
# Windows app and installer (output: desktop/target/release/bundle/nsis/)
cd desktop && npx tauri build

# Android app (output: android/app/build/outputs/apk/)
cd android && ./gradlew assembleRelease

# Tests
cd desktop && cargo test -p ekosistem-core
cd desktop/src-tauri && cargo test --lib
cd android && ./gradlew testDebugUnitTest
```

## Project structure

```text
docs/PROTOCOL.md     the protocol both apps speak
desktop/core/        Rust core: identity, pairing, transfer, discovery (standalone, tested)
desktop/src-tauri/   Tauri 2 desktop app (tray, window, notification band, updater)
desktop/ui/          desktop interface (HTML/CSS/JS, no build step)
android/             Android app (Kotlin, Jetpack Compose, NanoHTTPD, OkHttp)
```

## Languages

The default language is English and Turkish is an option. The core layers (Rust and Kotlin core) produce English messages only. Translation happens in the interface layers:

- Windows: `desktop/src-tauri/src/i18n.rs` (error messages, tray menu) and the `STRINGS` table in `desktop/ui/app.js`
- Android: `res/values/strings.xml` (English) and `res/values-tr/strings.xml`. `AppLocale` applies the chosen language to the app.

## Release keys

A signed release needs keys that are not in the repository. See [Releasing a new version](Releasing).
