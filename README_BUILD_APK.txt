THE LOST KING — ANDROID APP PROJECT

This project wraps the latest Phase 13.1 game HTML in an Android WebView.
The game is bundled locally, so it is designed to run offline and does not
need a website or internet connection.

BUILD THE APK
1. Install Android Studio on a Windows/Mac/Linux computer.
2. Open Android Studio.
3. Choose Open, then select this extracted folder: THE_LOST_KING_ANDROID_PROJECT.
4. Allow Android Studio to sync/download the Android Gradle Plugin and SDK.
5. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
6. When the build finishes, click "locate" in the notification.

Expected APK output:
app/build/outputs/apk/debug/app-debug.apk

INSTALL ON YOUR ANDROID PHONE
1. Transfer app-debug.apk to your phone.
2. Open it and allow installation from that source if Android asks.
3. Install and launch THE LOST KING.

PROJECT DETAILS
- App name: THE LOST KING
- Application ID: com.thelostking.game
- Minimum Android version: Android 6.0 (API 23)
- Full-screen immersive WebView
- JavaScript and local storage enabled for game logic/save data
- Bundled local HTML; no external libraries or remote assets detected
- Audio playback configured to allow game audio

IMPORTANT
This is an Android Studio project ZIP, not a compiled APK. A compiled APK
requires Android SDK/Gradle build tools. The game HTML is included in
app/src/main/assets/index.html.
