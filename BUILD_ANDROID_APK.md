# Building the Apna Saathi Android APK

## 1. Prerequisites
- JDK 17+
- Android SDK (API 36)
- `app/google-services.json` (already provisioned in `ApnaSathi-Complete-Source.zip`)

## 2. Build Debug APK Locally
```bash
chmod +x gradlew
./gradlew :app:testDebugUnitTest
./gradlew :app:assembleDebug
```
Output APK path:
`app/build/outputs/apk/debug/app-debug.apk`

## 3. Google Sign-In Setup
Google Sign-In requires the Firebase Android app's package name and signing
certificate fingerprints to match the APK being installed.

1. In Firebase Console, enable **Authentication -> Sign-in method -> Google**.
2. Under **Project settings -> Your apps -> Android app**, confirm the package
   name is `com.aistudio.apnasaathi.kxmzpq`.
3. Add the APK's SHA-1 and SHA-256 fingerprints. CI prints these in the
   workflow run summary; for a local APK, run:
   ```bash
   apksigner verify --print-certs app/build/outputs/apk/debug/app-debug.apk
   ```
4. Download the refreshed `google-services.json` and replace
   `app/google-services.json`, then rebuild.

The debug APK is signed with a generated debug keystore in CI unless the
repository has the `ANDROID_DEBUG_KEYSTORE_BASE64`,
`ANDROID_DEBUG_STORE_PASSWORD`, and `ANDROID_DEBUG_KEY_PASSWORD` Actions
secrets configured. Without those secrets, each CI APK has a different
fingerprint and must be registered separately. Never commit a keystore or
password to the repository.

## 4. Build Release Signed APK / AAB (For Google Play or Distribution)
**NEVER** commit keystores (`*.jks`, `*.keystore`) or passwords into source control or ZIP files.

1. Generate an upload keystore locally (one time):
   ```bash
   keytool -genkey -v -keystore my-upload-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
   ```
2. Export environment variables in your CI or terminal:
   ```bash
   export KEYSTORE_PATH="/absolute/path/to/my-upload-key.jks"
   export STORE_PASSWORD="<your-store-password>"
   export KEY_PASSWORD="<your-key-password>"
   ```
3. Register the release SHA-1 and SHA-256 certificates in **Firebase Console -> Project Settings -> Android App** so Google Sign-In works in release builds!
4. Run release build:
   ```bash
   ./gradlew :app:assembleRelease
   # Or for Google Play App Bundle:
   ./gradlew :app:bundleRelease
   ```

## 5. Automated GitHub Actions APK Build
A ready-to-use workflow is included at `.github/workflows/android-build.yml`. Push this repository to GitHub to run unit/Robolectric tests and download `apna-saathi-debug-apk` automatically from the Actions tab.

## 6. हिंदी में APK बनाने और इंस्टॉल करने की विधि
1. टर्मिनल में `./gradlew :app:assembleDebug` कमांड चलाएं।
2. `app/build/outputs/apk/debug/app-debug.apk` तैयार हो जाएगी।
3. इसे अपने फ़ोन में खोलकर **Install** पर टैप करें।
4. Play Store या पब्लिक रिलीज़ के लिए अपनी निजी `.jks` कीस्टोर फाइल अलग से सुरक्षित रखें (इसे कभी ZIP या GitHub पर अपलोड न करें)।
