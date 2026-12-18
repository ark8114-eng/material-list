# Plumber Material List - Android app project
App Created by Adepu Ravi Kumar, ark198114@gmail.com, 9177257431

Contents: a ready Android project (WebView app, plumbing icon, works offline, saves PDFs to the Downloads folder).
Needs Android 10 or newer.

## Easiest way to get the APK (no Android Studio, free, about 10 minutes, on a computer)
1. Create a free account at github.com and click New repository. Name it material-list. Keep it Public or Private.
2. Click "uploading an existing file". Drag in ALL the files and folders from inside this unzipped folder
   (app, .github, build.gradle, settings.gradle, gradle.properties, README.md). Click Commit changes.
   Check the hidden folder .github was uploaded. If it was not, use Add file > Create new file and type the name
   .github/workflows/build.yml then paste the contents of that file.
3. Open the Actions tab. Click "Build APK" then "Run workflow". Wait 3 to 5 minutes for the green tick.
4. Click the finished run, scroll to Artifacts, download Material-List-APK. Unzip it to get app-debug.apk.
5. Send app-debug.apk to your phone (WhatsApp, Telegram, Google Drive or USB cable).

## Install on the phone
1. Tap the APK file in Downloads / WhatsApp.
2. If Android says "install blocked": tap Settings and turn on "Allow from this source", go back, tap Install.
3. If Play Protect warns "unknown app": tap More details > Install anyway (the app is not on Play Store).
4. Open "Material List". The plumbing icon is on your home screen. If it is not, open the app drawer,
   long-press "Material List" and choose Add to Home screen.

## Using the app
- Fill job details, choose CPVC / SWR / OTHER ITEMS, type quantities.
- Save keeps the list on this phone. PDF creates the report and saves it in the Downloads folder, then opens it.
- Saved lists > Edit changes an old list. Saved lists > Open exported PDF to edit loads a PDF made by this app.

## Alternative: build with Android Studio
Open this folder in Android Studio, wait for Gradle sync, then Build > Build APK(s).

## Play Store release (API 36, signed AAB)
This project targets Android API 36. Two extra workflows are included in .github/workflows:
"1 - Create upload key (run ONCE)" and "2 - Build Play Store AAB". See PLAY-STORE-STEPS.txt in the Play Store kit.
Raise versionCode in app/build.gradle for every new Play Store upload.
