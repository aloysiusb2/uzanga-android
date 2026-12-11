> Build mirror of `android/` from the private uzanga-pos repo (the source of truth). Public only so GitHub builds it for free; it holds no keys or customer data.

# Uzanga POS for Android (Trusted Web Activity)

The Android app is a thin wrapper around the Uzanga web app (https://app.uzangapos.co.ke): no second codebase.
It opens full screen in Chrome (or the built-in WebView if Chrome is missing), so logins, data, M-Pesa, eTIMS,
offline sales, camera scanning, receipts and sharing all work exactly as on the web. Every web deploy updates the app.

- Package: `com.uzanga.pos` · Name: Uzanga POS · Launcher label: Uzanga · minSdk 21 (Android 5.0) · targetSdk 35
- Links to app.uzangapos.co.ke (e.g. from WhatsApp) open in the app. Web push shows as Android notifications.

## Build
GitHub Actions builds it (`.github/workflows/android.yml`): on changes under `android/`, on main, or by hand
(Actions → android → Run workflow, choose the version). Each main/manual run publishes a GitHub release with the
APK and its SHA-256. Locally: `cd android && gradle assembleRelease` (needs the Android SDK and Gradle 8.10+).

## Signing (do this once before the Play Store)
Without signing secrets the workflow makes a TEST build signed with a throwaway debug key: fine for trying on a
phone, but each build has a different key, so a new build must be uninstalled-then-installed, and Chrome shows
an address bar. For the permanent key, the owner creates a keystore and adds these repository secrets:
`ANDROID_KEYSTORE_B64` (base64 of the .jks), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` (and
`ANDROID_KEY_PASSWORD` if different). Keep a copy of the keystore offline: losing it means you can't update the app.
Then put the key's SHA-256 fingerprint (shown in the workflow summary) in Render env `ANDROID_CERT_SHA256`; after
the Play upload add the Play app-signing fingerprint too (Play Console → App integrity), comma-separated. With
matching asset links (`/.well-known/assetlinks.json`, served by `server/main.ts`) the address bar disappears.
