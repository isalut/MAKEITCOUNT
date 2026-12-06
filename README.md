# Make Today Count - APK build via GitHub

1. Create a new GitHub repository (empty).
2. Upload everything in this folder to it, INCLUDING the hidden `.github` folder
   (easiest: `git init && git add . && git commit -m "init" && git push`, or GitHub Desktop).
3. Open the repo > **Actions** tab > "Build Android APK" runs automatically on push
   (or click **Run workflow**). It takes about 5-8 minutes.
4. When it turns green, open the run and download **MakeTodayCount-debug-apk** under *Artifacts*.
   Unzip it to get `app-debug.apk`.
5. Copy the APK to your phone and install it (allow "Install unknown apps" when asked).

Notes
- Your app is `www/index.html`. Edit it, push again, and a new APK is built.
- Data is stored on the phone (localStorage). Use History & Backup > Download JSON Backup
  before uninstalling; on Android it opens the share sheet so you can save the file.
- This is a debug APK (fine for personal use). A Play Store release needs a signed release build.
- Change the app id/name in `capacitor.config.json` if you want (id cannot change after publishing).
