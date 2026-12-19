# Qty Suite APK build

Android wrapper (Capacitor) around the self-contained `www/index.html` (Qty Suite browser demo).

1. Push to the `qty-suite-apk` branch, or open Actions -> "Build Qty Suite APK" -> Run workflow.
2. When the run is green (about 5-8 minutes), download the **Qty-Suite-APK** artifact (zip with app-debug.apk).
3. Copy app-debug.apk to the phone, allow "Install unknown apps", and install.

To change the app, replace `www/index.html` and push again.
