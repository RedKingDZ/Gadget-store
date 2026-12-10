# Gadget Store — build the APK (Windows / Mac / Linux)

## One-time setup
1. **Node.js** (LTS, v22 or newer): https://nodejs.org
2. **Android Studio** (version 2025.2.1 or newer): https://developer.android.com/studio
   Open it once and finish the setup wizard — it downloads the Android SDK and the right Java for you.

## Build
Open a terminal **inside this folder** and run:

    npm install
    npm run android

That compiles the app, copies it into the Android project and opens Android Studio.

In Android Studio:
1. Wait until the progress bar at the bottom finishes ("Gradle sync"). The first time takes a few minutes.
   If it offers to install a missing SDK platform (Android 16 / API 36) → click **Install**.
2. Menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**
   (newer versions may word it *Generate App Bundles or APKs → Generate APKs* — same thing).
3. When "APK(s) generated" appears, click **locate**.

Your file: `android/app/build/outputs/apk/debug/app-debug.apk`

## Install on your phone
Send `app-debug.apk` to the phone (USB, Google Drive, Telegram, WhatsApp "Saved messages"…), open it, and allow
**"Install unknown apps"** for the app you opened it from when Android asks. Done — "Gadget Store" appears with its own icon.

## Using it safely
* Your data lives **only on the phone**. In the app: ⚙️ Settings → **Back up now**, then save the file to Google Drive / WhatsApp.
  To move to a new phone: install the APK, ⚙️ Settings → **Restore**, pick the backup file.
* **Uninstalling the app deletes its data.** Back up first.
* Installing a newer APK *over* the old one keeps the data — but only if it was built on the **same computer**
  (Android checks the signing key). If Android refuses to update, back up, uninstall, install, restore.
* The 👁️ button at the top hides buying prices and profits while a customer is looking at your screen.

## Changing the app later
Edit `src/App.jsx`, then run `npm run android` again and rebuild the APK.

## Troubleshooting
| Problem | Fix |
|---|---|
| `npm: command not found` | Reinstall Node.js, then reopen the terminal. |
| Android Studio doesn't open from `npm run android` | Open Android Studio manually → **Open** → choose the `android` folder in this project. |
| "SDK location not found" | Android Studio → Settings → Languages & Frameworks → Android SDK → apply, then sync again. |
| Gradle sync / build error | **File → Invalidate Caches → Restart**, then build again. |
| Phone says "App not installed" | Uninstall the old version first (after a backup), then install. |
