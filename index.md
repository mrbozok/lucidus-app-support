---
layout: default
title: BudgetBelt Support
description: Help and support for BudgetBelt - the privacy-first personal finance app for iPhone.
---

# BudgetBelt Support

**BudgetBelt** is a privacy-first personal finance app for iPhone. It imports your bank statements (CSV or PDF), categorises your transactions, surfaces recurring bills, and helps you track budgets — all 100% on-device.

If you have a question that is not covered here, please [get in touch](#contact).

---

## Getting Started

### How do I add my bank transactions?

1. Export a statement from your bank's website or app as a **CSV file** (or PDF if you use N26).
2. Open BudgetBelt and go to **Settings → Import**.
3. Tap **Import File** and select your file(s) from Files app.
4. Choose your bank from the preset list (or map columns manually).
5. Review the parsed transactions, then tap **Save**.

Supported banks with automatic presets: **Sparkasse, DKB, N26, ING-DiBa, Commerzbank, Barclays UK, Monzo, HSBC UK**.

Any other bank that exports a CSV will also work — you just map the columns manually once and BudgetBelt remembers the mapping for next time.

---

### What file formats are supported?

| Format | Supported |
|--------|-----------|
| CSV (comma or semicolon delimited) | Yes |
| N26 PDF bank statements | Yes |
| Other PDF statements | Not yet |
| OFX / QFX / MT940 | Not yet |

CSV files from German banks are fully supported, including UTF-8, ISO-8859-1 (Latin-1), and CP1252 encodings.

---

### How many files can I import at once?

You can import up to **12 files in one batch**, each up to **10 MB**. Files are processed one at a time and you confirm each before saving.

---

### Will importing the same file twice create duplicates?

No. BudgetBelt computes a stable hash for each transaction (based on date, amount, account, and merchant). Re-importing a file that has already been imported will show a **duplicate count** in the preview screen and skip those transactions automatically.

---

## Categorisation

### How does automatic categorisation work?

BudgetBelt runs each transaction through three steps in order:

1. **Your custom rules** — rules you create in Settings → Rules, matched by merchant name, description keyword, or regex pattern.
2. **Built-in merchant dictionary** — covers 50+ common merchants in Germany and the UK.
3. **Bank-supplied category** — used as a fallback for N26 PDF imports that include a category.

If none of these match, the transaction is left as **Uncategorised** so you can assign it manually.

---

### How do I change a transaction's category?

Tap any transaction in the **Dashboard** to open the Edit Transaction sheet. Tap the category field and use the tree picker to choose a new category. The change is saved immediately.

---

### How do I create a rule to auto-categorise future transactions?

Go to **Settings → Rules → +**. Set:
- **Match field** — Merchant name or description
- **Match type** — Contains, Equals, or Regex
- **Match value** — The text to look for
- **Category** — The category to assign

Higher-priority rules run first. Drag rules to reorder them.

---

### Can I create my own categories?

Yes. Go to **Settings → Categories** to add custom categories and assign them a colour. Custom categories appear in the tree picker alongside the built-in hierarchy.

---

## Dashboard

### What does the Dashboard show?

- **Monthly spend vs income** bar chart for the selected year
- **Category breakdown** — a collapsible tree of spending by category
- **Transaction list** — filtered by the categories and month you select
- Tap a bar in the chart to filter the rest of the Dashboard to that month
- Multi-select categories to see combined spending across several groups

---

### How do I filter by category or month?

- **Month**: tap a bar in the monthly chart.
- **Category**: tap one or more rows in the Category Breakdown section. Tap again to deselect.

---

## Analysis

### What does the Analysis view show?

- **Balance over time** — a smoothed chart of your running account balance. Set a starting balance in **Settings → Initial Balance** to anchor it correctly.
- **Recurring items** — automatically detected subscriptions, bills, and regular payments, with a calculated monthly burden (even for quarterly or annual charges).
- **Top merchants** — ranked by total spend.

---

### How does recurring detection work?

BudgetBelt scans the last 24 months of transactions and groups payments to the same merchant that occur at a regular interval (monthly, quarterly, or annual). It calculates a **monthly burden** so annual subscriptions are shown as their per-month cost. You can manually add or exclude any item using the controls in the Analysis view.

---

### The recurring list looks wrong. How do I fix it?

Tap **Refresh** in the Analysis view to re-run detection. If a specific item should not be listed as recurring, tap it and choose **Exclude**. You can also manually add a recurring item that was not detected.

---

## Budget

### How do I set a monthly spending goal?

Tap the **This Month** card at the top of the Budget view and enter a total amount. BudgetBelt will show your progress against this goal throughout the month.

---

### What are the category budget cards?

Each card shows a category's spending this month compared to its **24-month rolling average**. Cards with very low spend (under approximately 20 in your currency) are hidden by default to keep the view focused.

Tap **Add Category** to track a new category.

---

## Privacy

### Does BudgetBelt send any data to a server?

**No.** BudgetBelt makes zero outbound network requests. There are no accounts, no sync, no analytics, and no third-party SDKs. All data is stored in the app sandbox on your device using SwiftData.

---

### Where is my data stored?

Your data is stored in the **iOS app sandbox** on your device. It is included in iCloud backups if you have iCloud Backup enabled for this app, which means it is backed up encrypted to your own iCloud account — not to any BudgetBelt server.

---

### What happens to my data if I delete the app?

All data is permanently deleted with the app. There is no server-side copy.

---

### Can I export my data?

Yes. Go to **Settings → Export** to download all your transactions as a CSV file, which you can open in Numbers, Excel, or any spreadsheet app.

---

## Troubleshooting

### My CSV file is not being recognised

- Make sure the file extension is `.csv`.
- Try exporting from your bank again — some banks export HTML disguised as CSV.
- If your bank is not in the preset list, choose **Custom** in the bank picker and map the columns manually (Date, Amount, Merchant / Description are the minimum required).
- German CSV files that look garbled may need a different encoding — BudgetBelt tries UTF-8, ISO-8859-1, and CP1252 automatically, but if columns are completely empty, the file may be in an unsupported format.

---

### The balance chart does not start at the right value

Set a starting balance anchor in **Settings → Initial Balance**. Enter your account balance at the start of your earliest imported month and BudgetBelt will calculate the balance forward from that point.

---

### I imported transactions but the Dashboard is empty

- Check the **year picker** at the top of the Dashboard — it may be set to a year with no data.
- Make sure you tapped **Save** on the import preview screen (not just closed it).
- Pull down to refresh the Dashboard.

---

### How do I delete an account or all its transactions?

Go to **Settings → Accounts**, swipe left on the account, and tap **Delete**. This removes the account and all associated transactions permanently.

---

## Contact

Have a question, found a bug, or want to suggest a feature?

Email: **&#98;&#111;&#122;&#111;&#107;&#64;&#115;&#97;&#98;&#97;&#110;&#99;&#105;&#117;&#110;&#105;&#118;&#46;&#101;&#100;&#117;
**

Please include:
- Your iOS version
- A description of the issue
- If it is an import problem, the name of your bank and the file format you used (you do not need to attach the statement itself)

---

*BudgetBelt requires iOS 17 or later. Made with privacy in mind.*
