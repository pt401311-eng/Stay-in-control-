# STAY IN CONTROL — Android 2.3

A complete Android project for the offline-first STAY IN CONTROL personal dashboard.
The app runs its bundled HTML interface inside an Android WebView using AndroidX WebKit's local asset loader. It does not need a network connection for normal use.

## Build your APK with GitHub — no code editing required

1. Download this project ZIP and extract it.
2. Open your GitHub repository (or create a new repository named `Stay-in-control`).
3. Choose **Add file → Upload files**.
4. Upload **all files and folders inside this extracted project**, including the hidden `.github` folder. Do not upload only the outer ZIP.
5. Commit the upload to your repository's default branch.
6. Open the repository's **Actions** tab. The workflow named **Build STAY IN CONTROL APK** starts automatically after the commit. If it does not, open it and choose **Run workflow**.
7. Wait for the workflow to show a green check mark.
8. Open that successful run. Under **Artifacts**, download **STAY-IN-CONTROL-APK**.
9. Extract the downloaded artifact and install `STAY-IN-CONTROL-2.3-debug.apk` on your Android phone.

## App details

- Application ID: `com.stayincontrol.app`
- Version: `2.3.0`
- Minimum Android: 6.0 (API 23)
- Offline app interface and local WebView storage
- No account, server, analytics or internet permission is required
- Java 17, Android Gradle Plugin 8.7.3, Gradle 8.9, compile SDK 35

## Important data note

The Android APK stores its data separately from the GitHub Pages website because Android and Chrome use different app storage. Before switching, open the website's Settings → Backup and copy your backup JSON. Install the APK, open Settings → Backup, paste the JSON into the backup field and use Restore. Keep the original website until you have confirmed your data has transferred.

The in-app PIN is an app-level privacy barrier, not encryption. Keep exported backups private. Uninstalling the app can remove its local data.

## Build status

GitHub Actions builds the APK after you upload this project. This package has not been compiled on this machine because an Android SDK/Gradle build environment is not available here. The GitHub Actions result is the authoritative build check.
