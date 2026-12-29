# BD Moto Garage 3D v11

Android WebView + Three.js bike garage and ride simulator.

## Build on your PC (Android Studio)

1. Unzip / clone this repo
2. Open the folder in **Android Studio** (Giraffe or newer recommended)
3. Let Gradle sync
4. Run on device/emulator, or **Build → Build Bundle(s) / APK(s) → Build APK(s)**

## Build with GitHub Actions

Push this project to a GitHub repository. The workflow `.github/workflows/build-apk.yml` builds a **debug APK** on every push to `main`.

1. Create a new repo on GitHub
2. Upload all files from this ZIP (or `git push`)
3. Go to **Actions** tab → wait for the workflow
4. Download the APK from the workflow **Artifacts**

## Requirements

- minSdk 23 (Android 6.0+)
- Landscape orientation
- Internet optional (Three.js is loaded from CDN; offline needs local three.js)

## Version

- versionCode: 11
- versionName: 11.0
- package: `com.sajim.moto`
