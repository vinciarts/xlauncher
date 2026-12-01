# xlauncher

A lightweight, Material 3 Expressive Android home launcher (`io.github.vinciarts.xlauncher`).

## Download

Download the latest signed APK (~2.4 MB) from [GitHub Releases](https://github.com/vinciarts/xlauncher/releases).

## Highlights

- **Customizable Home & Dock**: Configurable grid columns/rows, optional infinite-loop paging, per-app 4-way swipe gestures, custom Home gestures & Home button actions, and native AppWidget hosting.
- **Organized App Drawer**: Exclusive top-level folder tabs with drag-to-move and drag-to-reorder, per-tab primary / "Show more" secondary section, optional bottom alignment, custom drawer menu actions, and universal search (apps, shortcuts, contacts, SAF-indexed local files, web & in-app search).
- **Backup & Restore**: Export/import full launcher configuration as JSON, including Home layout, Dock, gestures, drawer tabs, and tap-to-restore AppWidget placeholders.
- **Clean Footprint**: Stores settings solely in app-private DataStore (`xlauncher_prefs`), with zero external storage clutter.

## Local Build

Requires JDK 21 and Android SDK (compileSdk 36, minSdk 24).

```bash
# Debug build
gradle assembleDebug --no-configuration-cache

# Signed Release build (R8 + resource shrinking enabled)
KEYSTORE_PATH="$HOME/xlauncher-release.jks" \
STORE_PASSWORD="<store-password>" \
KEY_ALIAS="xlauncher" \
KEY_PASSWORD="<key-password>" \
gradle assembleRelease --no-configuration-cache
```

If `KEYSTORE_PATH` is omitted, Gradle defaults to `~/xlauncher-release.jks` with alias `xlauncher`. When signing credentials are not present, `assembleRelease` produces an unsigned APK.

## Release Workflow

Signing credentials (`KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`) are archived in your secrets manager and synced to GitHub Repository Actions Secrets.

To cut a new release:
1. Bump `versionCode` and `versionName` in `app/build.gradle.kts` and commit to `main`.
2. Push a version tag:
   ```bash
   git tag v0.1.2
   git push origin v0.1.2
   ```
3. `.github/workflows/release.yml` automatically builds, signs, generates `SHA256SUMS.txt`, and publishes the APK to GitHub Releases.
