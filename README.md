# Credit Card Statement OCR

**Scan a credit card statement. Get a ready-to-import journal entry.**

A desktop app that reads PDF credit card statements, pulls out every transaction, matches them to the right GL accounts, and exports clean CSVs you can import straight into NetSuite.

Built for a real accounting team. Used daily in production.

---

## Download & Try It

### **[>>> Download the Demo (Windows .exe) <<<](https://github.com/lwebster-portfolio/CC-Statement-OCR/releases/latest)**

1. Download **CC_OCR_Demo.zip** and extract it
2. Double-click **`>>> OPEN THIS - CC_OCR_Demo.exe`**
3. Upload one of the included sample statements from the `samples/` folder
4. Watch it extract transactions, match GL accounts, and export a journal entry CSV

> Demo is capped at 10 transactions per statement. The included Amex sample is whitelisted for full access.

---

## Screenshots

The app ships with **dark and light themes**, toggled with the button in the top-right corner.

**Dark mode:**

![Dark mode - Review](screenshots/image6.png)

**Light mode:**

![Light mode - Review](screenshots/image2.png)

---

## What It Does

- **Reads PDF statements** — OCR via Tesseract with image preprocessing (denoise, deskew, adaptive threshold)
- **Detects the card issuer** — Chase, Amex, Citi formats recognized automatically
- **Matches GL accounts** — Fuzzy matching that learns from your corrections and gets smarter over time
- **Handles intercompany** — DUE FROM/TO accounts auto-generate Advanced Intercompany Journal Entries
- **Reconciles balances** — Beginning/ending balance tie-out before you export
- **Exports NetSuite CSVs** — Regular journal entries + intercompany entries as separate files
- **Also accepts CSV/Excel** — Skip OCR entirely for digital statement exports
- **Works offline** — No internet, no cloud, no API keys. Everything runs locally.
- **Ships as a single .exe** — No installation. Double-click and go.

---

## Tech Stack

Python, PySide6 (Qt 6), Tesseract OCR, OpenCV, SQLite with FTS5, rapidfuzz, PyInstaller

---

## How the OCR Pipeline Works

```
PDF Statement
  --> Poppler (rasterize at 300 DPI)
  --> OpenCV (grayscale > denoise > adaptive threshold > deskew)
  --> Tesseract (text extraction)
  --> Issuer-specific parser (Chase/Amex/Generic)
  --> Fuzzy GL matcher (FTS5 narrowing + rapidfuzz scoring)
  --> Review & export
```

---

*Created by Landon Webster*
