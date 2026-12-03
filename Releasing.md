# Releasing a new version

## 1. Prepare

1. Increase the version number in both places. The two must be identical.
   - `desktop/src-tauri/tauri.conf.json`: `"version"`
   - `android/app/build.gradle.kts`: `versionName`, and `versionCode` (a whole number that must grow with every release)
2. Describe the changes in `RELEASE_NOTES.md` at the root of the repository. This text becomes the release notes on GitHub and the "What's new" text inside the apps.

## 2. Build and publish

```bash
scripts/release.sh
```

The script builds the signed Android APK and the signed Windows installer, writes `latest.json`, creates a GitHub release named `v<version>` and uploads the files. The `gh` command-line tool must be logged in.

## 3. What each file is for

| File | Used by |
|---|---|
| `Ekosistem_<version>_x64-setup.exe` | Windows: manual installation and the updater |
| `Ekosistem_<version>_x64-setup.exe.sig` | signature of the installer |
| `latest.json` | Windows updater: version, notes, download address and signature |
| `Ekosistem-<version>.apk` | Android: manual installation and the in-app update |

The Windows updater reads `latest.json` from the latest release. The Android app asks the GitHub API for the latest release and uses the first `.apk` file in it. If GitHub provides a SHA-256 digest for that file, the download is checked against it.

## Release keys (keep a backup)

| Key | Location | Purpose |
|---|---|---|
| Android signing key | `android/keystore/ekosistem-release.jks` and `android/keystore.properties` | signs the APK |
| Windows updater key | `desktop/.keys/ekosistem.key`, `desktop/.keys/ekosistem.key.pub`, `desktop/.keys/signing.env` | signs the installer; the public key is in `tauri.conf.json` |

None of these files are in the repository. If the Android key is lost, existing users cannot update the app and have to uninstall and reinstall it. If the Windows key is lost, installed apps reject every new update.

To create the updater key once: run `npx tauri signer generate -w .keys/ekosistem.key` and store its password in `.keys/signing.env` as `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`.

## Build without publishing

```bash
desktop/build-release.sh
cd android && ./gradlew assembleRelease
```

## Google Play

Publishing on Google Play needs a one-time developer account. If the app moves to the Play Store, keep the same application id (`com.caner.ekosistem`) and the same signing key, so that users who installed the APK can update without uninstalling.
