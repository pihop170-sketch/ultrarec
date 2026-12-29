# UltraRec

Android screen recorder project. The project includes a GitHub Actions workflow so the APK can be built in the cloud without Android Studio or AndroidIDE.

## Build APK using GitHub (from a phone)
1. Create a repository on GitHub and upload the contents of this folder (the `.github` folder must be included).
2. Open the repository's **Actions** tab.
3. Select **Build UltraRec APK** and tap **Run workflow** (or push to `main` / `master`).
4. Wait for the workflow to finish successfully.
5. Open the completed workflow run, scroll to **Artifacts**, and download `UltraRec-debug-apk`.
6. Extract the downloaded ZIP; install `app-debug.apk` on the phone.

## Local build
Requires JDK 17 and Gradle 8.9: `gradle assembleDebug`.

## Current implementation
- Android MediaProjection screen capture.
- MP4 output in Movies/UltraRec.
- HEVC video encoder, requested 60 FPS and 35 Mbps.
- Microphone audio (requires permission).
- Output dimensions are scaled to fit within 2560x1440 while preserving the device aspect ratio.

Important: Android/device encoder capabilities vary. A 1440p60 HEVC recording is requested, but the hardware may reject it or produce a lower effective frame rate. System/internal audio capture is not included in this first build; only microphone audio is recorded. The app uses the system screen-capture consent dialog.
