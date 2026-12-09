# Pocket — Expense Tracker

A lightweight, responsive expense tracker built with vanilla HTML, CSS and JavaScript. It is designed to work as a static GitHub repository and can be published with GitHub Pages.

## Features
- Add, view and delete expense entries with amount, date, category, payment mode and optional note.
- Default categories: Rent, Food, Gas, Shopping, Grooming and Recharge.
- Add/remove your own categories and payment modes in Settings.
- Dashboard totals, transaction count, daily average and category breakdown.
- Filter dashboard by a From / To date range, or quickly select This month / All time.
- Custom accent colours, preset palettes and dark/light mode.
- Animated food illustration and rupee app icon.
- Export CSV, download/import JSON backup.
- Responsive layout for desktop and mobile.
- No build step, dependencies or server required.

## Run locally
Download or clone this repository, then open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload all files and folders from this project, keeping the `assets` folder.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your main branch and `/ (root)`, then Save.
6. Open the published URL shown by GitHub Pages.

## Data storage and privacy
Entries and settings are stored in the browser's `localStorage` on the device/browser where you use the app. They are not automatically synced between devices or browsers. Use **Settings → Backup & privacy** to download a JSON backup regularly. Clearing browser data can erase locally stored entries.

## Project structure
```text
pocket-expense-tracker/
├── index.html
├── styles.css
├── app.js
├── README.md
└── assets/
    └── icon.svg
```
