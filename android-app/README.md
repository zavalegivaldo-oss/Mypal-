# MYPAL Android app

This standalone Capacitor project wraps the existing website at
`https://mypal-cewh.vercel.app/`. It does not copy, replace, or edit the
website's HTML, CSS, JavaScript, or backend. The app uses the website URL
directly over HTTPS in its Android WebView; the small `www/index.html` file is
only a fallback redirect if the remote URL cannot be used.

## Build locally

Requirements: Node.js 24, JDK 21, and Android SDK Platform 36 / Build Tools
36.0.0.

```sh
npm ci
npx cap sync android
cd android
./gradlew assembleDebug
```

The installable debug APK is written to
`android/app/build/outputs/apk/debug/app-debug.apk`. Debug signing is provided
by Android Gradle Plugin and is for testing only.

## Build with GitHub Actions

Push changes to this project or run **Build MYPAL Android APK** manually from
the repository's **Actions** tab. After the run succeeds, open its summary and
download the `MYPAL-ANDROID-APK` artifact. GitHub requires an authorized user
to sign in to download artifacts.

Install the downloaded APK on an Android phone by opening it and approving
Android's install-from-this-source prompt if shown. Android's explicit user
approval is required; the app does not attempt silent installation.

## Release signing

For a signed release:

1. Generate a private upload keystore on a trusted machine with
   `keytool -genkeypair -v -keystore mypal-upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias mypal`.
   Keep it outside the repository and keep a secure backup.
2. Add GitHub Actions secrets named `ANDROID_KEYSTORE_BASE64`,
   `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and
   `ANDROID_KEY_PASSWORD`. `ANDROID_KEYSTORE_BASE64` is the base64 encoding of
   the `.jks` file (for example, `base64 -w 0 mypal-upload.jks` on Linux).
3. Add a release signing configuration to
   `android/app/build.gradle` that decodes the base64 secret into a temporary
   keystore on the runner and reads the remaining values from environment
   variables. Then add a protected release workflow that builds
   `assembleRelease` and uploads only the signed output.

Never commit the keystore or its passwords. This workflow intentionally builds
only a debug-signed APK; release signing is not enabled until those secrets
and a release build configuration are explicitly added.

## App icon and PWA

The Android launcher uses the existing official artwork from the repository's
`icons/` directory, copied into Android density-specific resources. Adaptive
icon resources use the same artwork rather than new artwork. The website's
existing manifest and service worker are left unchanged. Its page already
checks `display-mode: standalone` (and the iOS standalone property) when
deciding whether it is running standalone.
