# Expense Tracker: Android & iOS build

Your web app lives in `www/index.html`. Capacitor wraps it in a native app shell.

## One-time setup
1. Install **Node.js LTS** (nodejs.org).
2. Install **Android Studio** (developer.android.com/studio). For iOS you also need a Mac with **Xcode**.
3. In this folder run:
   ```bash
   npm install
   npx cap add android
   npx cap add ios          # Mac only
   npx cap sync
   ```

## Run on your phone (Android)
1. Enable Developer options on the Samsung phone (Settings → About phone → tap Build number 7 times), then turn on **USB debugging**.
2. Run `npx cap open android`. Android Studio opens the project.
3. Press ▶ Run and choose your phone. The app installs and starts.

## Make a release file
- **Android (Google Play):** in Android Studio choose **Build → Generate Signed App Bundle (.aab)**. Create a keystore the first time and **back it up**: losing it means you can't update the app. Create a Google Play Console developer account ($25 one-time) and upload the .aab.
- **iOS (App Store):** on a Mac, run `npx cap open ios`, then in Xcode choose **Product → Archive**. Requires the Apple Developer Program ($99/year).

## Changing the app
Edit `www/index.html`, then run `npx cap sync` and rebuild. Your data is kept on the device, so updates don't erase it. Use **Settings → Back up data** before any reinstall.

## App icon and splash screen
Put a 1024×1024 PNG at `resources/icon.png` and optionally `resources/splash.png` (2732×2732), then run:
```bash
npx @capacitor/assets generate
```

## Notes
- Chart.js and SheetJS load from a CDN, so the first launch needs internet. To work fully offline, download those two files into `www/vendor/` and change the `<script>` tags to point there.
- Share and Excel export use the native share sheet inside the app.
- Store listing needs a privacy policy. Your data stays on the device, which simplifies this.
