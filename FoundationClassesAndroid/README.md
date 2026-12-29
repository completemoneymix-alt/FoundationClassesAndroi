# Foundation Classes Android App

A lightweight Android WebView wrapper for https://fcsherghati.in/.

## Build with Android Studio
1. Install Android Studio (with Android SDK 35 and JDK 17).
2. Open this folder as an existing project.
3. Wait for Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Build APK automatically with GitHub
1. Create a new GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Select **Build Android APK** and click **Run workflow** (or push to `main`).
4. Open the completed workflow run and download the `Foundation-Classes-APK` artifact. It contains `app-debug.apk`.

The app loads the live website, so an internet connection is required. Pages on `fcsherghati.in` stay inside the app; links to other domains open in the phone's browser.
