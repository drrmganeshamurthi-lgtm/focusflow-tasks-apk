# FocusFlow Tasks

Generated with **APK Builder Studio** (No-Code Android APK Pipeline).

- **Package ID:** `com.apkstudio.focusflow`
- **Version:** `1.0.0` (code `1`)
- **App Mode:** `native`
- **Default Build Variant:** `debug`

## Automatic APK Builds (GitHub Actions)

Every push to `main` automatically compiles an installable `.apk` using GitHub Actions and publishes it directly under **Releases** for 1-tap installation on your Android phone.

You can also trigger a build manually anytime:
1. Open the **Actions** tab in this repository.
2. Select **Build & Release Android APK** -> **Run workflow**.
3. Choose `debug` or `release` and click **Run workflow**.
4. Download the compiled `.apk` directly from the **Releases** page on your phone!

## Optional: Permanent Play Store Release Signing
Add these GitHub Repository Secrets if you want release builds signed with your own permanent keystore:
- `KEYSTORE_BASE64`
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`
