# PRO CHESS GAME BY PROTIK — Android build package

This package includes the Android Studio project and a GitHub Actions workflow. The launcher icons have been replaced with the image supplied in the chat.

## Build an installable test APK using GitHub (phone-friendly)

1. Create a new GitHub repository (or use your own private repository).
2. Upload the **contents** of this ZIP to the repository root (the `app/` folder and `.github/` folder must be at the top level).
3. Open the repository's **Actions** tab.
4. Select **Build Pro Chess Android APK**, then tap **Run workflow**.
5. When the workflow finishes successfully, open that run and download the artifact named **Pro-Chess-Game-debug-APK**. Extract it and install `app-debug.apk` on your Android phone.

The debug APK uses the development URL and Google test ad IDs. It is for testing only, not for Uptodown publication.

## Before publishing

- Confirm that the production URL in `app/build.gradle.kts` is deployed and publicly reachable. It currently points to the Cloud Run URL documented by the source project; it could not be checked from this build environment.
- Test all app features, sign-in, AI/backend endpoints, rewards, and offline/network error behavior. The Android app is a WebView wrapper and requires the hosted website/backend; the web app is not bundled offline inside this APK.
- Confirm ownership and configuration of the production AdMob App ID/ad unit IDs, privacy policy, consent flow, and applicable store policies. Do not use live ads during testing; debug build is configured for test ads.
- Create and securely back up a release keystore. Never commit the keystore or passwords to GitHub. A release APK/AAB must be signed with a key you control.

Application ID: `com.protik.prochess`  
App label: `PRO CHESS GAME BY PROTIK`  
Version: `2.0.0` (versionCode 2)
