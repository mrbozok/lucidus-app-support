---
layout: default
title: Lucidus Support
description: Help for Lucidus, the iPhone and iPad app that reads your bank statements on your device and explains German bank terms in plain English.
---

# Lucidus Support

**Lucidus** reads your bank statements on your iPhone or iPad, sorts your spending into categories, finds your regular bills and tracks a monthly budget. It explains German bank terms in plain English and checks every N26 PDF statement against the bank's own totals.

Your data stays on your device unless you choose to use the optional AI Advisor. See the [Privacy Policy](privacy/).

If your question isn't answered here, please [get in touch](#contact).

---

## Getting started

### How do I add my transactions?

1. Go to **Settings → Import Bank Statement**.
2. Tap the import area and choose one or more files: an **N26 PDF statement**, or a **CSV file** exported from any bank.
3. For a CSV file, choose your bank or tap **Map columns manually** and pick the Date, Amount and Description columns. Lucidus remembers the mapping for next time.
4. Check the preview, then tap **Import**.

You can also add a transaction by hand with the **+** button on the Dashboard.

### Can I try the app without my own statement?

Yes. On the import screen, tap **Try a sample statement** to import a made-up N26 PDF into its own account, which you can delete afterwards. With no data at all, the Dashboard also offers **Try with sample data**.

### How many files can I import at once?

Up to **12 files** at a time, each up to **10 MB**. They are processed one after another, and you confirm each one.

### What does "Totals match your statement" mean?

When you import an N26 PDF, Lucidus adds up the money in and money out it has read and compares them with the totals printed on the statement. If they match to the cent, nothing was missed or misread. If they don't, it shows the difference so you can compare the list with your PDF.

### Will importing the same file twice create duplicates?

No. Transactions that are already in the app are recognised and skipped, and the preview shows how many duplicates it found.

---

## German bank terms explained

### What is "What is this?"

Tap a transaction to open it. For many German terms, such as *Rundfunkbeitrag*, *Lastschrift* or *Rücklastschrift*, a **What is this?** section explains in plain English what the payment is and what you can do about it, with a link to the official source. The explanations are built into the app and work offline.

---

## Categories and rules

### How are transactions sorted into categories?

Lucidus checks, in this order: your own rules, its built-in rules, a list of common merchants, and the category printed on N26 statements. Anything that doesn't match is left as **Uncategorised**.

### How do I change a transaction's category?

Tap the transaction, choose a new category and tap **Save**. To do the same for future transactions from that merchant, turn on **Create or update custom rule** before saving.

### Can I write my own rules or categories?

Yes, in **Settings → Automation**: **Categorisation Rules** to match text in the description, and **Categories** to add your own groups and categories.

---

## Dashboard, Budget and Analysis

### Dashboard

Your income and spending for the year, money in and out by month, spending by category, and all transactions. Tap a month in the chart or a category to filter the list.

### Budget

Set a monthly spending goal and see whether you're on track. Each category shows this month's spending on a bar, compared with your target, or with your average over the previous 12 months if you haven't set one. Teal is under 80%, amber from 80%, and red from 110%. Your top merchants for the month are listed at the bottom.

### Analysis

Your balance over time (taken from the balances printed on your statements), your regular **Subscriptions & Bills** with a monthly total, and the optional **AI Advisor**.

### A regular bill is missing, or something isn't a bill

Regular payments are found automatically. To add or remove one, open the transaction and turn **Recurring Transaction** on or off, or use **Settings → Automation → Recurring Overrides**.

---

## AI Advisor (optional)

### What does it do?

It sends a summary of your spending to **OpenAI** or **Anthropic** and shows their analysis and suggestions, which you can track as actions.

### What do I need?

Your own API key from OpenAI or Anthropic, added in **Settings → AI Advisor**. The key is stored in the iOS Keychain on your device, and the provider charges your key for each analysis (usually under €1).

### What gets sent?

Before the first analysis, a screen lists exactly what is sent and what isn't, and nothing is sent until you agree. Account names, IBANs and notes are never sent. Details are in the [Privacy Policy](privacy/). You can withdraw consent or remove your key at any time in **Settings → AI Advisor**.

---

## Your data

### Where is my data stored?

On your device, inside the app. There's no account and no Lucidus server. If you use iCloud Backup, your device backup includes the app's data, encrypted in your own iCloud account.

### Can I export or back up my data?

Yes, in **Settings**: **Exports** gives you your transactions or a monthly summary as a CSV file, and **Backup & Restore** saves everything to a file you can restore later or on another device. AI Advisor keys are not included in backups.

### How do I delete my data?

To delete one account and its transactions, go to **Settings → Accounts**. To delete everything, including saved AI Advisor keys, use **Settings → Danger Zone → Clear all data**.

---

## Troubleshooting

### My CSV file isn't read correctly

- Make sure it's a `.csv` file exported from your bank.
- Choose **Map columns manually** and pick the Date, Amount and Description columns.
- Lucidus handles the usual German formats (commas or semicolons, and the common text encodings). If the columns come out empty, try exporting the file from your bank again.

### My PDF isn't accepted

Only **N26** PDF statements can be read at the moment. For other banks, export a CSV file instead.

### The Dashboard is empty after an import

Check the year at the top of the Dashboard, and make sure you tapped **Import** on the preview screen.

---

## Contact

Have a question, found a bug, or want to suggest something? Email **&#98;&#111;&#122;&#111;&#107;&#64;&#115;&#97;&#98;&#97;&#110;&#99;&#105;&#117;&#110;&#105;&#118;&#46;&#101;&#100;&#117;**

Please include your iOS version and what happened. For an import problem, tell us the bank and the file type. Please don't send your statement.

---

*Lucidus requires iOS 18 or later.*
