# Expenses — Personal Finance Tracker

A simple, private expense tracker that runs in any browser and can be packaged as an Android app. It tracks your balance, deposits, expenses, recurring bills, credit cards and quick-add purchases, with monthly budgets, charts and Excel/CSV export.

All data stays on your device. There is no server and no account.

## Screenshots

### Desktop

| Dashboard | Add expense |
|---|---|
| ![Dashboard](static/dashboard.png) | ![Add expense](static/expense.png) |

| History | Recurring |
|---|---|
| ![History](static/history.png) | ![Recurring](static/recurring.png) |

| Cards | Settings |
|---|---|
| ![Cards](static/cards.png) | ![Settings](static/settings.png) |

### Mobile

<table>
  <tr>
    <td align="center"><img src="static/dashboard-mobile.png" width="220" alt="Dashboard on mobile"><br><sub>Dashboard</sub></td>
    <td align="center"><img src="static/expense-mobile.png" width="220" alt="Add expense on mobile"><br><sub>Add expense</sub></td>
    <td align="center"><img src="static/history-mobile.png" width="220" alt="History on mobile"><br><sub>History</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="static/recurring-mobile.png" width="220" alt="Recurring on mobile"><br><sub>Recurring</sub></td>
    <td align="center"><img src="static/cards-mobile.png" width="220" alt="Cards on mobile"><br><sub>Cards</sub></td>
    <td align="center"><img src="static/settings-mobile.png" width="220" alt="Settings on mobile"><br><sub>Settings</sub></td>
  </tr>
</table>


---

## Features

- **Balance at a glance.** Current balance = opening balance + deposits − expenses paid by UPI/cash − card payments. Unpaid card spending is tracked separately and only deducted when you pay the card. A progress bar shows how much of your available money you've spent.
- **Deposits.** Record money coming in (salary, freelance, gifts) with a date and an optional note.
- **Categories and sub-categories.** Eight defaults are included, each with sensible sub-categories (Food, Housing, Transport, Bills & Subscriptions, Health, Shopping, Entertainment, Other). Add or remove your own.
- **One-time and repeating expenses.** Repeat daily, weekly, monthly or yearly, and choose how you paid: UPI, Cash or Card.
- **Recurring items.** Rent, subscriptions, EMIs. Entries are created automatically on each due date. Edit a rule, skip its next occurrence, pause or resume it, set an end date, and see your estimated monthly commitment and upcoming occurrences.
- **Quick add.** Save fixed-cost items you buy often (for example, "Poha — ₹40"). Tap one on the Add screen to record it for today, and undo if you tapped by mistake.
- **Credit cards.** Add each card you use. Card expenses are logged against the card and your balance isn't reduced until you record a payment in the Cards tab. Payments above the logged outstanding are allowed (for taxes or fees you didn't log) and flagged on the card.
- **Monthly budgets.** In Settings → Monthly budgets, set an overall monthly limit and/or per-category limits. The dashboard's Budgets card shows progress bars for whichever month you're viewing, with "left"/"over" amounts and an over-budget count. Each month starts fresh.
- **Currency.** Pick ₹ (Indian Rupee), $, €, £ or ¥ in Settings → Currency. Every amount updates across the app; changing it does not convert existing numbers.
- **Edit anything.** Expenses, deposits, recurring rules and card payments can all be edited after the fact.
- **Undo after delete.** Deleting an expense, deposit, recurring rule, card payment or quick item shows an Undo button in the toast for a few seconds.
- **Dashboard.** A month selector — or choose **Custom range…** and pick any two dates (From / To) right on the dashboard; stats, daily-spending, category and recent-transaction cards then cover that period, and the choice is remembered until you clear it or pick a month again (monthly **Budgets** and **Insights** stay month-only). Balance hero, stat cards (spent in month/period, daily average, largest expense, categories used), Budgets, Insights (vs last month, savings rate, average per category, card outstanding, category changes) and charts for:
  - daily spending
  - category split
  - top sub-categories
  - monthly totals
  - balance over time
  - category distribution explorer (time range, clickable categories with sub-category and trend detail)
- **History.** Every transaction grouped by day, with search, category chips, and filters for date range, type and payment method (plus quick ranges like *This month* and *Last 30 days*). On phones the filters fold behind a **Filters** button with a count badge. Edit or delete any row.
- **Reports & backup.** Export an Excel workbook (Summary, Transactions with running balance, Monthly, By Category), download a CSV for Google Sheets / Numbers, share the report, or back up and restore all data as JSON.
- **Dark mode.** A light/dark toggle in the top bar and Settings.
- **Responsive design.** A sidebar on desktop and a bottom tab bar on phones (Home, Add, History, Recurring, Cards, Settings).

---

## Quick start (browser)

1. Open `www/index.html` in a modern browser, or host the `www/` folder on a static host (see below).
2. Go to **Settings** and set your **opening balance**, currency and any budgets.
3. Optionally, add your own categories, sub-categories and quick-add items, and add your cards on the **Cards** tab.
4. Start recording on the **Add** tab.

The page loads two libraries from a CDN on first launch (Chart.js and SheetJS), plus the Inter font. An internet connection is needed for that first load. See *Offline use* below.

### Hosting for free

Any static host works. Two simple options:

- **Netlify Drop:** go to app.netlify.com/drop and drag the `www/` folder onto the page.
- **GitHub Pages:** push the repository, then publish the `www/` folder as the site (for example with the *Static HTML* GitHub Pages action, pointed at `www`).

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
Expense Tracker App/
├── www/index.html          # The whole web app (HTML, CSS and JavaScript)
├── static/*.png            # Screenshots used in this README
├── capacitor.config.json   # Capacitor config (webDir: www, appId, app name)
├── package.json            # Capacitor dependencies and sync scripts
├── package-lock.json
├── README.md               # This guide
├── .specify/, .github/     # Spec Kit tooling (not part of the app)
└── android/, ios/          # Generated by `npx cap add android` / `npx cap add ios`
```

The whole app lives in `www/index.html` — edit that file, then run `npx cap sync android` before each Android build.

### Inside `www/index.html`

- **Styles:** design tokens in `:root` (colours, radius, shadows, light and dark themes) and component classes, with mobile-first media queries at 600px, 700px, 900px, 1000px and 1100px.
- **Markup:** sidebar, top bar, the `#view` container, the bottom tab bar, a toast (with an optional Undo button) and a modal confirmation dialog.
- **Script sections:**
  - Constants and helpers (currencies, default categories, payment methods, money and date formatting, icons, escaping, toasts, undo, confirmation dialog)
  - Data (`load`, `save`, `seed`, `normalizeDb`, recurring processing)
  - Navigation and rendering (`go`, `render`, Chart.js setup)
  - One `render…` function per tab (Dashboard, Add, History, Recurring, Cards, Settings)
  - Dashboard widgets (budgets, insights, charts, category explorer)
  - Actions (add, edit, delete with undo, deposits, quick add, recurring controls, card payments)
  - Reports and backup (Excel, CSV, share, JSON export/import)
  - Native support (detects Capacitor and uses the Filesystem and Share plugins)

---

## Data model

Everything is stored as one JSON object:

```json
{
  "opening": 10000,
  "currency": "₹",
  "theme": "light",
  "categories": [
    { "id": "k3j2h1", "name": "Food", "subs": [{ "id": "a1b2", "name": "Groceries" }] }
  ],
  "expenses": [
    { "id": "x9", "date": "2026-12-20", "amount": 250, "subId": "a1b2", "desc": "Weekly shop", "method": "upi", "recurringId": null }
  ],
  "recurring": [
    { "id": "r1", "desc": "Rent", "amount": 12000, "subId": "…", "freq": "monthly", "next": "2027-01-01", "endDate": "", "active": true, "method": "upi" }
  ],
  "quickItems": [{ "id": "q1", "name": "Poha", "amount": 30, "subId": "…" }],
  "deposits": [{ "id": "d1", "date": "2026-12-01", "amount": 50000, "note": "Salary" }],
  "cards": [{ "id": "card1", "name": "HDFC Credit Card", "last4": "4821" }],
  "cardPayments": [{ "id": "p1", "cardId": "card1", "date": "2026-12-25", "amount": 6000, "note": "Statement payment" }],
  "budgets": { "monthly": 32000, "cats": { "Food": 5000, "Housing": 16000 } },
  "dashRange": { "from": "2026-12-10", "to": "2027-01-15" }
}
```

- Expenses reference sub-categories by ID, so adding or removing categories never breaks history.
- Dates are `YYYY-MM-DD` in local time.
- Money is stored as numbers rounded to two decimals.
- `method` is `upi`, `cash` or `card`; card expenses store the `cardId` they were paid with. Expenses created from a quick-add item keep `quickId`, and automatic recurring entries keep `recurringId`.
- `budgets.cats` maps category names to their monthly limits; only positive values are kept.
- `dashRange` is the dashboard's custom date range (`from`/`to`, or both empty for month mode).
- Older saves and backups are upgraded on load: missing fields (cards, card payments, budgets, currency, theme, payment methods) fall back to safe defaults.

---

## Where your data lives

| Version | Storage | Notes |
|---|---|---|
| Browser | `localStorage`, key `expense-tracker-v1` | Per browser profile and per site address |
| Android app | WebView `localStorage` in the app's private storage | Removed when you uninstall or clear app data |
| Exports | Wherever you save them | Plain files (`.xlsx`, `.csv`, `.json`) |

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
| Recurring names look cut off | Update to the latest `www/index.html` and run `npx cap sync android`. |

---

## Roadmap

- App PIN lock
- Encrypted backups with a passphrase (AES-GCM via the Web Crypto API)
- Multi-device sync (needs a backend such as Supabase or MongoDB with an API)
- Bundled offline libraries and an app icon
- Budget alerts and notifications (the dashboard already tracks monthly budgets)

---

## Licence

Private, personal use. Add a licence file before sharing publicly.