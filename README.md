# 💰 Expense Tracker

A simple, private expense tracker in Indian Rupees (₹) — built as a single HTML file with no dependencies and no sign-up. Add income and expenses, see your balance at a glance, and understand where your money goes with a category breakdown.

![No build step](https://img.shields.io/badge/build-none-brightgreen) ![Single file](https://img.shields.io/badge/single--file-HTML-blue) ![Private](https://img.shields.io/badge/data-stays%20in%20your%20browser-purple)

## ✨ Features

- **Add income & expenses** — amount (₹), category, date, and an optional note
- **Live totals** — balance, total income, and total expenses, formatted in Indian numbering (₹1,00,000 style)
- **Spending by category** — visual bars showing how much each expense category takes, with percentage share
- **Smart categories** — Food & Dining, Groceries, Transport, Rent & Bills, Shopping, Health, Entertainment, Education for expenses; Salary, Freelance, Business, Gift for income
- **Filter entries** — view all entries, expenses only, or income only
- **Delete entries** — remove any entry with one tap, or clear everything
- **Export to CSV** — download your entries for Excel / Google Sheets
- **Private by design** — everything is stored in your browser's `localStorage`; nothing is sent to any server
- **Dark, modern UI** — fully responsive, works great on mobile and desktop

## ▶️ How to run

No installation or build step needed:

1. Download or clone this project.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).

That's it — start adding entries. Your data is saved automatically on that device/browser.

> Tip: to use it like an app on your phone, open the page in your mobile browser and choose **“Add to Home screen.”**

## 🛠️ Tech

- **HTML5** — semantic markup, single file
- **CSS3** — custom properties, Grid/Flexbox, responsive layout, dark theme (no frameworks)
- **Vanilla JavaScript** — no libraries; `localStorage` for persistence, `Intl.NumberFormat('en-IN')` for ₹ formatting

## 📁 Project structure

```
expense-tracker/
├── index.html   # The entire app: markup, styles, and logic
└── README.md    # This file
```

## 🔒 Privacy

All entries live only in your browser under the `expenseTracker.entries.v1` localStorage key. Clearing your browser data will remove them — use **Export CSV** to keep a backup.

---

Made with plain HTML, CSS & JavaScript.
