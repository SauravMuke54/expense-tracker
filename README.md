# Expenses — Personal Finance Tracker

A simple, private expense tracker that runs in any browser and can be packaged as an Android app. It tracks your balance, deposits, expenses, recurring bills and quick-add purchases, with charts and Excel export.

All data stays on your device. There is no server and no account.

## Screenshots

### Desktop

| Dashboard | Add expense |
|---|---|
| ![Dashboard](static/dashboard.png) | ![Add expense](static/expense.png) |

| History | Recurring |
|---|---|
| ![History](static/history.png) | ![Recurring](static/recurring.png) |

| Settings | |
|---|---|
| ![Settings](static/settings.png) | |

### Mobile

<table>
  <tr>
    <td align="center"><img src="static/dashboard-mobile.png" width="220" alt="Dashboard on mobile"><br><sub>Dashboard</sub></td>
    <td align="center"><img src="static/expense-mobile.png" width="220" alt="Add expense on mobile"><br><sub>Add expense</sub></td>
    <td align="center"><img src="static/history-mobile.png" width="220" alt="History on mobile"><br><sub>History</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="static/recurring-mobile.png" width="220" alt="Recurring on mobile"><br><sub>Recurring</sub></td>
    <td align="center"><img src="static/settings-mobile.png" width="220" alt="Settings on mobile"><br><sub>Settings</sub></td>
    <td></td>
  </tr>
</table>


---

## Features

- **Balance at a glance.** Current balance = opening balance + deposits − expenses, with a progress bar showing how much of your available money you've spent.
- **Deposits.** Record money coming in (salary, freelance, gifts) with a date and an optional source.
- **Categories and sub-categories.** Eight defaults are included (Food, Housing, Transport, Bills & Subscriptions, Health, Shopping, Entertainment, Other). Add, rename-by-recreating, or remove your own.
- **One-time and repeating expenses.** Repeat daily, weekly, monthly or yearly.
- **Recurring items.** Rent, subscriptions, EMIs. Entries are created automatically on each due date. Pause, resume or delete them, and see your estimated monthly commitment.
- **Quick add.** Save fixed-cost items you buy often (for example, "Poha — ₹30"). Tap one on the Add screen to record it for today.
- **Dashboard.** Stat cards (spent this month, daily average, largest expense, categories used) and charts for:
  - daily spending
  - category split
  - top sub-categories
  - monthly totals
  - balance over time
- **History.** Every transaction grouped by day, with search, category filters and delete.
- **Excel export.** A workbook with Summary, Transactions (with running balance), Monthly and By Category sheets.
- **Share.** On a phone, the report opens the system share sheet (email, WhatsApp, Save to Files, and so on).
- **Backup and restore.** Export all data as JSON and restore it on another device or after reinstalling.
- **Responsive design.** A sidebar on desktop and a bottom tab bar on phones.

---

## Quick start (browser)

1. Open `index.html` in a modern browser, or host the folder on a static host (see below).
2. Go to **Settings** and set your **opening balance**.
3. Optionally, add your own categories, sub-categories and quick-add items.
4. Start recording on the **Add** tab.

The page loads two libraries from a CDN on first launch (Chart.js and SheetJS), plus the Inter font. An internet connection is needed for that first load. See *Offline use* below.

### Hosting for free

Any static host works. Two simple options:

- **Netlify Drop:** go to app.netlify.com/drop and drag the folder onto the page.
- **GitHub Pages:** push the folder to a repository and enable Pages in the settings.

Hosting only serves the page. Your data is still stored in each browser, not on the host.

---

## Android app (Capacitor)

The `www/` folder holds the same `index.html`, wrapped by [Capacitor](https://capacitorjs.com) so it runs as a native Android app.

### Requirements

- Node.js 18 or newer
- Android Studio, with the Android SDK installed (the first-run wizard installs it)
- Optional: a Mac with Xcode for iOS builds

### Build steps

```bash
npm install
npx cap add android        # first time only
npx cap sync android       # run after every change to www/index.html
cd android
./gradlew assembleDebug    # debug APK
```

The debug APK is written to:

```
android/app/build/outputs/apk/debug/app-debug.apk
```

Copy it to your phone and install it. You may need to allow installs from the app you opened it with.

If Gradle reports `SDK location not found`, create `android/local.properties` containing:

```
sdk.dir=/Users/<you>/Library/Android/sdk
```

### Release build (Play Store)

1. In Android Studio: **Build → Generate Signed App Bundle / APK**.
2. Create a keystore the first time. **Back it up**, because you need it for every future update.
3. Upload the `.aab` file to Google Play Console (one-time $25 developer fee).

### iOS (optional)

On a Mac, run `npx cap add ios` and then `npx cap open ios`. Building for the App Store needs an Apple Developer Program membership.

### App icon and splash screen

Place a 1024×1024 PNG at `resources/icon.png` (and optionally `resources/splash.png`, 2732×2732), then run:

```bash
npx @capacitor/assets generate
```

---

## Project structure

```
expense-app/
├── index.html          # The whole web app (HTML, CSS and JavaScript)
└── README.md

expense-mobile/
├── www/index.html      # Copy of the app used by Capacitor
├── capacitor.config.json
├── package.json
└── README.md           # Android/iOS build guide
```

Keep `www/index.html` in sync with `expense-app/index.html` before each build.

### Inside `index.html`

- **Styles:** design tokens in `:root` (colours, radius, shadows) and component classes, with media queries at 600px and 900px.
- **Markup:** sidebar, top bar, the `#view` container, the bottom tab bar, a toast and a modal.
- **Script sections:**
  - Constants and helpers (money, dates, icons, escaping, toasts, confirmation dialog)
  - Data (`load`, `save`, `seed`, `processRecurring`)
  - Navigation and rendering (`go`, `render`, Chart.js setup)
  - One `render…` function per tab
  - Actions (add, delete, pause, restore, quick add, deposits)
  - Excel export, sharing and backup
  - Native support (detects Capacitor and uses the Filesystem and Share plugins)

---

## Data model

Everything is stored as one JSON object:

```json
{
  "opening": 10000,
  "categories": [
    { "id": "k3j2h1", "name": "Food", "subs": [{ "id": "a1b2", "name": "Groceries" }] }
  ],
  "expenses": [
    { "id": "x9", "date": "2026-12-20", "amount": 250, "subId": "a1b2", "desc": "Weekly shop", "recurringId": null }
  ],
  "recurring": [
    { "id": "r1", "desc": "Rent", "amount": 12000, "subId": "…", "freq": "monthly", "next": "2027-01-01", "active": true }
  ],
  "quickItems": [{ "id": "q1", "name": "Poha", "amount": 30, "subId": "…" }],
  "deposits": [{ "id": "d1", "date": "2026-12-01", "amount": 50000, "note": "Salary" }]
}
```

- Expenses reference sub-categories by ID, so renaming a category never breaks history.
- Dates are `YYYY-MM-DD` in local time.
- Money is stored as numbers rounded to two decimals.

---

## Where your data lives

| Version | Storage | Notes |
|---|---|---|
| Browser | `localStorage`, key `expense-tracker-v1` | Per browser profile and per site address |
| Android app | WebView `localStorage` in the app's private storage | Removed when you uninstall or clear app data |
| Exports | Wherever you save them | Plain files (`.xlsx`, `.json`) |

Clearing browser data or app data erases the expenses. **Back up regularly** from Settings → Reports & backup.

Devices don't sync. To move data, export a backup on one device and restore it on the other.

---

## Security and privacy

- **Local only.** Nothing is sent to a server.
- **Not encrypted.** Data in `localStorage` is plain text, and so are JSON backups and Excel files. Anyone with access to an unlocked device can read them.
- **Protect the device.** Use a screen lock, and only install APKs and browser extensions you trust.
- **Handle exports carefully.** Delete old backups and reports from Downloads, and avoid emailing sensitive reports.
- **External scripts.** Chart.js, SheetJS and Google Fonts load from CDNs. Pinned versions reduce the risk, and bundling them locally removes it.

---

## Offline use

The app itself works offline once it's open, but the first launch needs internet to load:

- Chart.js — `cdnjs.cloudflare.com`
- SheetJS (xlsx) — `cdnjs.cloudflare.com`
- Inter font — `fonts.googleapis.com`

To make it fully offline, download `chart.umd.min.js` (Chart.js 4.4.1) and `xlsx.full.min.js` (SheetJS 0.18.5) into a `vendor/` folder, change the two `<script src>` tags to `vendor/…`, and remove the Google Fonts links. The system font stack will be used instead of Inter.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Charts are missing | The Chart.js CDN didn't load. Check your connection and reload. |
| Excel or share does nothing | The SheetJS CDN didn't load. Check your connection. |
| `Could not find the web assets directory: ./www` | Create `www/` and put `index.html` inside. |
| `SDK location not found` | Install the Android SDK in Android Studio and set `sdk.dir` in `android/local.properties`. |
| `Could not read script capacitor.settings.gradle` | Run `npx cap sync android` from the project root first. |
| Gradle download times out | Check your network or VPN. You can download the Gradle zip manually and point `distributionUrl` in `gradle-wrapper.properties` at it. |
| Installed app shows an empty dashboard | Data is per browser or app. Restore a JSON backup from Settings. |
| Recurring names look cut off | Update to the latest `index.html` and run `npx cap sync android`. |

---

## Roadmap

- App PIN lock
- Encrypted backups with a passphrase (AES-GCM via the Web Crypto API)
- Multi-device sync (needs a backend such as Supabase or MongoDB with an API)
- Bundled offline libraries and an app icon
- Monthly budgets with alerts

---

## Licence

Private, personal use. Add a licence file before sharing publicly.