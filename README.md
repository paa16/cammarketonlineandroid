# CamMarketOnline Android app

A native Android shell that opens https://cammarketonline.com. It sets the number on the app icon through the phone's launcher.

## Build (on your computer, with Android Studio installed)
1. Unzip this folder. In a terminal inside it, run: `npm install`
2. Run: `npx cap sync android`
3. Run: `npx cap open android` (Android Studio opens)
4. Build > Build Bundle(s) / APK(s) > Build APK(s)
5. Install the APK on your phone and allow notifications when asked.

## Notes
- The number uses ShortcutBadger, so it only shows on launchers it supports. Some phones (including some Oppo/Realme models) may need testing.
- Alerts when the app is fully closed need Firebase Cloud Messaging. That is not set up yet.

## Build on GitHub (no Android Studio needed)
1. Create a new **private** repository on GitHub, for example `cammarketonline-android`.
2. Upload everything in this folder to it (the `.github` folder must be included).
3. Open the repository's **Actions** tab, choose **Build Android APK**, then **Run workflow**.
4. When the run finishes, open it and download **cammarketonline-debug-apk** from the bottom of the page. Unzip it and install `app-debug.apk` on your phone.

The workflow runs automatically on each push to `main` too.
