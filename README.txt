PROJECT AYANOKOJI — ANDROID APK BUILD PROJECT

This is an Android WebView wrapper around the offline Mind Training OS HTML app.
It creates a real installable Android APK. App data is stored locally on the device
using the browser's local storage. No account or cloud sync is included.

BUILD THE APK WITHOUT INSTALLING ANDROID STUDIO:
1. Create/sign in to a GitHub account.
2. Create a NEW repository, e.g. project-ayanokoji-android.
3. Upload the CONTENTS of this folder to the repository (not the parent folder).
4. Open the repository's Actions tab.
5. Select "Build Android APK" and press "Run workflow" (or push to main).
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run, scroll to Artifacts, and download
   Ayanokoji-Mind-Training-APK.
8. Extract the downloaded artifact ZIP. Tap app-debug.apk on your Android phone
   and allow installation from that source if Android asks.

The generated app-debug.apk is a debug-signed APK suitable for personal testing
and sideloading. For Play Store publication, create a release-signed AAB/APK.
