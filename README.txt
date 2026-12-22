Sewing Technology Android project. Developer: Dhruvin Darji. AI generated app.

Way 1, Android Studio (on a computer)
1. Unzip, then File > Open and choose the SewingTechApp folder.
2. Wait for sync. Accept any SDK download it asks for.
3. Build > Build App Bundle(s) / APK(s) > Build APK(s).
4. APK: app/build/outputs/apk/debug/app-debug.apk

Way 2, GitHub (no software to install)
1. Create a new repository on github.com.
2. Upload the CONTENTS of the SewingTechApp folder (app, build.gradle, settings.gradle).
3. The hidden .github folder is often skipped by upload. If so, use Add file > Create new file,
   name it .github/workflows/build-apk.yml and paste in the contents of that file.
4. Open the Actions tab, open the Build APK run, download SewingTech-apk and unzip it.

This makes a test (debug) APK for sharing with students. Google Play needs a signed release build.
