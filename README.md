# Qualicatch APK build

1. Create a new GitHub repository (private is fine).
2. Upload everything in this folder (keep the `.github` folder, `www`, `package.json`, `capacitor.config.json`).
3. Open the repo -> Actions tab -> "Build Android APK" runs automatically (or press "Run workflow").
4. When it turns green (about 5-8 minutes), open the run and download the **Qualicatch-APK** artifact (a zip containing app-debug.apk).
5. Copy app-debug.apk to the phone, allow "Install unknown apps", and install.

To change the app, edit `www/index.html` and push again.
