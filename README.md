# Chess Puzzle Trainer — Android prototype

This is an Android Studio project using a WebView UI and chess.js for legal chess move validation.

## Build an APK
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder in Android Studio.
3. Allow Gradle sync to finish.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK is usually at `app/build/outputs/apk/debug/app-debug.apk`.

## Important
- The prototype uses chess.js 0.10.3 from a CDN, so the first run needs internet access.
- The supplied puzzle FENs and solution lines have been carried over as provided. Some source comments already suggest uncertain solutions. They must be validated and corrected before calling this a finished puzzle book app.
- This project is a starter Android Studio source project, not a prebuilt APK.
