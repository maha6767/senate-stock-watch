# 🏛 Senate Stock Watch

A clean, searchable tracker for U.S. Senate stock trade disclosures required by the **STOCK Act (2012)**.

**[View Live Site →](https://YOUR-USERNAME.github.io/senate-stock-watch)**

![Senate Stock Watch Screenshot](https://via.placeholder.com/800x400?text=Senate+Stock+Watch)

---

## Features

- 🔍 Search by senator name or stock ticker
- 🎛 Filter by transaction type, party, and asset class
- 📊 Live stats: total filings, buys, sells, unique senators
- 🗂 Sortable columns
- 📄 Paginated results
- 📱 Mobile responsive

## Data Source

Disclosures are required within **45 days** of a transaction under the STOCK Act. Public data is available from:

- [Senate eFD System](https://efts.senate.gov) — official government disclosures
- [Senate Stock Watcher](https://senatestockwatcher.com) — community-maintained JSON API (free)
- [Quiver Quantitative](https://www.quiverquant.com/sources/senatetrading) — clean API with history

> The current version uses seed data. See **Connecting Live Data** below to fetch real disclosures.

---

## 🚀 Deploy to GitHub Pages (5 minutes)

### Step 1 — Create the repo

1. Go to [github.com/new](https://github.com/new)
2. Name it `senate-stock-watch`
3. Set it to **Public**
4. Click **Create repository**

### Step 2 — Upload the files

1. Click **"uploading an existing file"** on the repo page
2. Drag in `index.html` and `README.md`
3. Click **Commit changes**

### Step 3 — Enable GitHub Pages

1. Go to **Settings → Pages**
2. Under **Source**, select `Deploy from a branch`
3. Choose branch: `main`, folder: `/ (root)`
4. Click **Save**

Your site will be live at:
```
https://YOUR-USERNAME.github.io/senate-stock-watch
```
(Takes ~1 minute to go live)

---

## Connecting Live Data

To swap in real Senate disclosure data, replace the `RAW_DATA` array in `index.html` with a fetch call:

```javascript
// Using senatestockwatcher.com (free, no API key needed)
const response = await fetch('https://senate-stock-watcher-data.s3-us-west-2.amazonaws.com/aggregate/all_transactions.json');
const data = await response.json();
```

Then map the fields to match the shape used in the app:
```javascript
const RAW_DATA = data.map(t => ({
  senator:  t.senator,
  state:    t.state || '—',
  party:    t.party || '?',
  ticker:   t.ticker || 'N/A',
  company:  t.asset_description,
  type:     t.type,           // "Purchase", "Sale", "Sale (Partial)"
  amount:   t.amount,
  date:     t.transaction_date,
  asset:    t.asset_type,
  days:     daysSince(t.transaction_date)
}));
```

---

## Project Structure

```
senate-stock-watch/
├── index.html   ← entire app (single file, no dependencies)
└── README.md    ← this file
```

No build step, no npm, no framework — just open `index.html` in a browser.

---

## License

MIT — free to use, modify, and share.
