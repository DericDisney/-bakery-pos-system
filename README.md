# Annapoorna Bakery — POS & Inventory Management System

A real-time, cloud-synced point-of-sale and business management web app built for a small family-run bakery. Deployed and actively used in production for daily billing, inventory tracking, and financial reporting.

**🔗 Live Demo:** [Add your Netlify link here]

---

## Why I built this

My family runs a small bakery that sells a mix of bought packaged goods (chips, biscuits, soft drinks), fresh snacks made and sold loose on certain days, and house-made packaged items (cookies, murukku, etc.). Existing POS software was either too expensive, too complex, or didn't fit this specific mixed-inventory model. I designed and built a system from scratch around how the business actually operates.

The app is in active daily use at the shop.

## Features

- **Point-of-sale billing** — tap-to-add product grid, live cart, auto-calculated totals, printable receipt view
- **Inventory management** — stock tracking across three distinct product categories (bought packets, loose-made items, packed house-made items), with low-stock alerts and stock-value summaries
- **Sales reporting** — revenue, cost, and profit broken down by day/week/month/all-time, with category-wise revenue splits and top-seller rankings
- **Expense tracking** — manual ledger for ingredient and supply purchases, categorized, with month/year spend totals
- **Real-time multi-device sync** — built on Firebase Firestore, so billing on a phone at the counter and checking reports on a laptop stay in sync automatically, with no manual refresh
- **Offline resilience** — local caching means the app stays usable and shows the last-synced data even with a flaky connection, then syncs once back online
- **Password-gated access** — simple shop-level authentication suited to a small trusted-staff environment
- **Fully responsive** — single codebase works across mobile, tablet, and desktop with adaptive navigation (bottom tab bar on mobile, side rail on desktop)

## Tech Stack

- **Frontend:** Vanilla JavaScript, HTML5, CSS3 (no framework — single-file architecture for simplicity and zero build step)
- **Backend / Database:** Firebase Firestore (real-time NoSQL database, free tier)
- **Hosting:** Netlify (static hosting with continuous deploy)
- **Design:** Custom design system (warm bakery-themed palette, Fraunces + Space Grotesk typography), fully responsive layout, no UI framework dependency

## Architecture Notes

- Single-page application with tab-based navigation across four modules: Billing, Inventory, Reports, Money
- All state changes (sales, stock updates, expense entries) write to Firestore and broadcast to all connected devices via `onSnapshot` real-time listeners
- Local-storage caching layer provides instant load and graceful offline degradation
- No backend server required — Firestore security rules and the app-level password handle access control for this use case

## Setup / Running Locally

This is a static single-file app with no build step.

1. Clone the repo
2. Create a free [Firebase](https://firebase.google.com) project and enable Firestore Database
3. Replace the placeholder `firebaseConfig` object near the top of `index.html` with your own Firebase project credentials
4. Open `index.html` in a browser, or serve it with any static file server (e.g. VS Code Live Server)

Full step-by-step setup instructions (including Firestore security rules and free hosting deployment) are in [`SETUP_GUIDE.md`](./SETUP_GUIDE.md).

> Note: the `firebaseConfig` in this repo uses placeholder values. The live demo link above points to a deployment running with real, properly-scoped credentials.

## Screenshots

*(Add 2–3 screenshots here: the billing screen, the reports/category breakdown, and the inventory view — these matter a lot for a portfolio repo. Take them from your live site and drop the image files into a `/screenshots` folder, then reference them like:)*

```md
![Billing screen](./screenshots/billing.png)
![Reports screen](./screenshots/reports.png)
```

## Future Improvements

- Login-based access control (per-staff accounts instead of a shared password)
- Barcode scanning for packaged product billing
- Ingredient-level cost tracking for made items (recipe-based costing)
- Export reports to PDF/Excel

---

Built by Deric Disney
