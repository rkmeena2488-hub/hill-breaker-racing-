# Hill Rush Racing – Android project

The game is `www/index.html`. This project wraps it with Capacitor.

## Easiest: build the APK in the cloud (no installs)
1. Create a free GitHub account and a new repository.
2. Upload everything in this folder (keep the `.github` folder).
3. Open the repository's **Actions** tab, choose **Build Android APK**, press **Run workflow**.
4. When it finishes, download `hill-rush-debug-apk` from the run page. Unzip it and install `app-debug.apk` on your phone.

## Build on your own PC
Install Node 20, Java 17 and Android Studio, then:
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
In Android Studio set `android:screenOrientation="sensorLandscape"` on the activity in AndroidManifest.xml if you want landscape only.

## Play Store release
Play needs a signed Android App Bundle (.aab), not the debug APK.
1. Change `appId` in `capacitor.config.json` to your own unique id (for example `com.yourstudio.hillrush`) before the first `cap add android`. It cannot change after publishing.
2. In Android Studio: **Build > Generate Signed App Bundle / APK > Android App Bundle**, and create a new keystore. Back up the keystore and its passwords; losing them blocks future updates.
3. Upload the .aab in Google Play Console. You will also need an app icon, screenshots, a privacy policy URL and the content rating form.
