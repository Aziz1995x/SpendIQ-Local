# SpendIQ Local

<p align="center">
  <img src="assets/spendiq-hero.png" alt="SpendIQ Local — Free, Private, ML-Powered Personal Finance Intelligence" width="100%">
</p>

<p align="center">
  <strong>Institutional-grade spending analytics, Monte Carlo forecasting, and on-device machine learning — 100% free, 100% local, and built for everyone.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Privacy-100%25_On--Device-0b8a67?style=flat-square" alt="100% On-Device Privacy">
  <img src="https://img.shields.io/badge/Apple_Shortcuts-Ready-2a3bdb?style=flat-square" alt="Apple Shortcuts Ready">
  <img src="https://img.shields.io/badge/Local_LLM-Enrichment-6b5bd2?style=flat-square" alt="Local LLM Enrichment">
  <img src="https://img.shields.io/badge/Zero_Cloud-Offline_PWA-0e1520?style=flat-square" alt="Offline PWA">
</p>

---

No subscriptions. No bank logins. No cloud servers. No data harvesting. Just drop your JSON file into your browser and unlock a complete personal finance intelligence suite that runs entirely on your device.

## Watch It In Action

<!-- Drag and drop SpendIQ_Demo_Pro_v3.webm (or your H.264 MP4) directly into the GitHub README editor below to generate an inline video player, or use assets/spendiq-demo.gif -->
[SpendIQ_Demo_Pro_v3.webm](https://github.com/user-attachments/assets/5997512f-ee67-4ff3-a6b2-218db02845d1)

*One-tap Apple Shortcut entry → On-device LLM enrichment → Instant SpendIQ Local dashboard & Monte Carlo forecast.*

---

## The Modern Local Finance Workflow

<p align="center">
  <img src="assets/spendiq-pipeline.png" alt="SpendIQ Local On-Device Automation Pipeline" width="100%">
</p>

You don't need expensive finance apps or invasive bank-linking aggregators to understand your money. You can build a completely private, automated pipeline in minutes:

1. **Log Spendings Effortlessly with Apple Shortcuts**  
   There are already tons of great tutorials online showing how to log daily expenses in seconds using **Apple Shortcuts** (via Control Center, Apple Pay triggers, Back Tap, Action Button, or a home-screen widget).

2. **Enrich Every Transaction with an On-Device LLM**  
   Take that workflow one step further: pass your raw expense text through an **on-device LLM** (such as Apple Intelligence or a local model) right inside your Shortcut to automatically clean merchant names, assign categories and expense concepts, flag items for review, and save the enriched record to a local **JSON file**.

3. **Unlock Advanced Analytics with SpendIQ Local**  
   Drop that JSON file into **SpendIQ Local** — our open-source, single-file web app — and instantly turn raw spending logs into interactive visualizations, smart budgets, recurring-bill detection, and probabilistic month-end forecasts.

---

## Why SpendIQ Local?

Most "free" finance trackers lock forecasting, anomaly detection, and deep analytics behind monthly paywalls — or monetize your financial history. **SpendIQ Local makes advanced financial analytics and ML algorithms free for everyone:**

- **100% Private & Offline-First:** Your JSON file never leaves your device. All calculations, budgets, adjustments, and ML feedback stay strictly in your browser (`localStorage`).
- **Monte Carlo Month-End & 30-Day Forecasting:** Separates fixed bills, frequent repeat habits, and everyday spending, then runs **1,500 Monte Carlo simulations** to project your likely month-end range and your exact probability of going over budget per category.
- **On-Device Recurring Spend Detection (Hybrid Rules + ML):** Combines canonical rules with **TF-IDF cosine similarity** entity resolution and a calibrated **on-device logistic regression classifier** to automatically spot bills and subscriptions — and learns locally from your ticks and removals.
- **Isolation Forest Outlier Detection:** Automatically flags unusual transactions that deviate from your normal spending patterns so you can review them at a glance.
- **Smart Variance & Price-Drift Analysis:** Breaks down *why* your spending changed month-over-month (fixed bills vs. one-offs vs. purchase frequency vs. ticket size) and uses **Theil–Sen robust regression** to track whether your repeat purchases are getting more expensive over time.
- **Interactive Everything:** Filter by year, month, category, search query, or drag the interactive timeline brush. Explore calendar heatmaps, K-means day profiles, core vs. one-off splits, and full historical forecast backtesting.
- **Installable PWA:** Host it free on GitHub Pages and install it to your iPhone, Android, or desktop home screen like a native app.

---

## Quick Start

### Option 1: Run Locally in 5 Seconds (Zero Setup)
1. Download or clone this repository.
2. Double-click `index.html` to open it in any modern browser.
3. Click **Choose JSON file** (or drag and drop `sample_data.json` onto the page), or click **Explore with sample data** to test-drive every feature immediately.

### Option 2: Host Free on GitHub Pages (Installable PWA)
1. Fork or push this repository to your GitHub account.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select `main` and `/ (root)`, then click **Save**.
4. Open your live URL (`https://<your-username>.github.io/<repo-name>/`) on mobile or desktop and tap **Add to Home Screen** / **Install**.

---

## Expected JSON Format

Have your Apple Shortcut + on-device LLM save your transactions as a top-level JSON array or an object containing a `transactions` array (see `sample_data.json` for a full example):

```json
{
  "transactions": [
    {
      "date": "15-Dec-2026",
      "description": "Weekly Groceries",
      "merchant": "FreshMart",
      "expense_concept": "Groceries",
      "expense_category": "Groceries",
      "expense_type": "Essential",
      "amount": 1420,
      "confidence": 0.96,
      "review_required": "No"
    }
  ]
}
```

- **Required fields:** `date` (`DD-MMM-YYYY` or `DD/MM/YYYY`) and `amount` (positive for expenses, negative for refunds/cashback).
- **Optional enrichment fields:** `description`, `merchant`, `expense_concept`, `expense_category` (or `category`), `expense_type`, `confidence` (`0`–`1`), `review_required` (`"Yes"` / `"No"`), `group_id`.

---

## Built for Everyone

Take back control of your financial data. Star the repo, fork it, customize it, and share it with anyone who believes personal finance intelligence should be **private, local, and free**.
