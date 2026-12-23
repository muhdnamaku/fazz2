# Fazzstore Order Android (WebView wrapper)

A simple Android app that opens the Fazzstore Apps Script order web app.

## App URL (permanent)
`https://script.google.com/macros/s/AKfycby7u7FLaqhXJVB70_u5hWW_dVwJsVKg-4zt9vbb0QQ/exec`

## Build an APK (recommended: Android Studio)
1. Install **Android Studio** (includes Android SDK + JDK).
2. Open this folder: `AndroidApp/` (File > Open).
3. Let Gradle sync finish.
4. Build debug APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
   - Output: `app/build/outputs/apk/debug/app-debug.apk`
5. Copy the APK to your phone and install (enable "Install unknown apps").

## Build from command line (if you have JDK + Android SDK)
- Windows: `gradlew.bat assembleDebug`
- macOS/Linux: `./gradlew assembleDebug`

## Notes
- This is a WebView wrapper (loads the /exec URL). When you deploy a new Apps Script version, the app shows it automatically (no APK rebuild needed).
- File upload (casing / damage photos) is supported via the web form file picker.
- Package: `com.fazzstore.order`, minSdk 24.
