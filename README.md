# Expense Ledger

A single-file, browser-based personal finance tool that reads your bank
statements, classifies every movement, and builds a monthly summary with charts.
Everything runs locally in your browser — **no server, no accounts, no data ever
leaves your device**.

![Expense Ledger — dashboard](expense-ledger-portada-readme.png)

[![Live demo](https://img.shields.io/badge/demo-live-C85A3C?style=flat-square)](https://edumentorclases.github.io/Expense-Ledger/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
![HTML](https://img.shields.io/badge/HTML5-single_file-e34f26?style=flat-square)
![JS](https://img.shields.io/badge/JavaScript-no_build-f7df1e?style=flat-square)
![Chart.js](https://img.shields.io/badge/charts-Chart.js-ff6384?style=flat-square)

### 🔗 [Try the live demo →](https://edumentorclases.github.io/Expense-Ledger/)

*Tip: click **Load sample data** to explore the dashboards with example movements — no bank statement needed.*

Built as one self-contained `index.html` (vanilla JS + a few CDN libraries).
Open it in any modern browser or host it on GitHub Pages.

## Features

- **Import** statements from **Revolut, BBVA, ING, Santander** and others, in **CSV, Excel (.xlsx/.xls)** or **PDF**. CSV/Excel are the most reliable; PDF reading is best-effort and depends on the browser.
- **Smart parsing** that handles different bank layouts: comma- and dot-decimal formats, signed and unsigned amounts, balance-based direction detection, and automatic exclusion of internal transfers (money-market funds, top-ups, transfers to yourself).
- **Auto-classification** into 20+ categories (Rent, Supermarket, Eating out, Transport, Subscriptions, Health, Pharmacy, Debts, Invest, Wallet, …) grouped into four types: **Fixed expenses**, **Guilt-Free (GLC)**, **Investment** and **Savings**.
- **Review before saving**: every imported movement lands in an editable table; fix the classification, type, description or bank, then save to the local database.
- **Persistent database** stored in your browser, with backup/restore to a JSON file and CSV export.
- **Three separate ledgers**: expenses, income/salary, and wallet & investments — kept apart so allocations never inflate your spending.
- **Dashboards**: monthly comparison (Fixed vs Guilt-Free), income vs expenses, spending by category, per-category monthly evolution, and per-classification breakdown for a selected month.
- **Annual balance**: Total Yearly Net Income, Total Yearly Expense and Surplus/Deficit, per year.
- **Budget tab**: the 60/20/10/10 rule applied to any monthly salary you enter.
- **Manual entry** for expenses, income/salary and wallet/investment movements, in case a statement isn't read completely.

## Usage

1. Open `index.html` in your browser (double-click it, or serve it — see below).
2. Go to **Import**, pick your bank, and drop your statement (CSV/Excel recommended). Or click **Load sample data** to explore.
3. Review the parsed movements, adjust anything, and press **Save to database**.
4. Explore the **Database** and **Budget** tabs.

Tip: for Spanish banks, exporting **Excel or CSV** from your online banking gives perfect results and avoids the browser's PDF limitations.

## Privacy

All processing happens client-side in JavaScript. There is no backend and no
network request with your data. Your database lives in your browser's local
storage; use **Backup** to export it to a JSON file you control.

## Run locally / host

It's a static file, so any of these work:

```
# just open it
open index.html            # macOS
# or serve it
python3 -m http.server 8000   # then visit http://localhost:8000
```

To publish on **GitHub Pages**: push this repo, then enable Pages (Settings →
Pages → Deploy from branch → `main` / root). The app is served from `index.html`.
This repo's live demo runs at
[edumentorclases.github.io/Expense-Ledger](https://edumentorclases.github.io/Expense-Ledger/).

## Tech

Vanilla HTML/CSS/JS, no build step. Loaded from CDN at runtime:
[Chart.js](https://www.chartjs.org/), [PDF.js](https://mozilla.github.io/pdf.js/),
[SheetJS](https://sheetjs.com/) and [PapaParse](https://www.papaparse.com/).
Fonts: DM Sans, DM Mono, Fraunces (Google Fonts).

## License

MIT — see [LICENSE](LICENSE).
