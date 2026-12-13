# Stock Rug — Binary Releases

**Stock Rug** is a fast, local-first portfolio analytics app built in Rust + React/ECharts. It turns your brokerage activity export into **101 portfolio insights**, option & event contract analytics, FIFO tax lots & wash-sale flags, historical Time-Weighted Return (TWR) vs S&P 500 (`SPY`), portfolio risk metrics, 10,000-path Monte Carlo simulations, and walk-forward ML forecasts.

> **Binaries only:** This repository contains **only compiled executables and platform installers** (no source code).

---

## Downloads by Platform

| Platform | Binary / Package | Status |
|---|---|---|
| **Windows (x64)** | [`windows/StockRug.exe`](windows/StockRug.exe) (Desktop App)<br>[`windows/stockrug-cli.exe`](windows/stockrug-cli.exe) (CLI) | Available |
| **macOS (Universal)** | `macos/StockRug-*.dmg` / `stockrug-cli-macos-universal` | Ready for macOS build |
| **Android** | `android/StockRug-*.apk` | Ready for Android SDK build |
| **iOS** | `ios/StockRug-*.ipa` | Ready for Xcode build |

---

## Supported Brokerages

- **Robinhood** — Supported (`.xlsx`, `.xls`, `.xlsm`, `.csv`)
- **Fidelity, Charles Schwab, Webull, Vanguard, E\*TRADE, Interactive Brokers, SoFi Invest** — *Coming Soon (Development in progress)*

---

## How to Get Your Robinhood Excel / CSV Sheet

Stock Rug reads Robinhood's **Activity Report** export directly (CSV or Excel).

### From Robinhood Web (Recommended)
1. Sign in at **robinhood.com**.
2. Go to **Account** (top right) → **Reports and Statements** (or **Statements & History**).
3. Under **Reports**, select **Generate New Report** (or **Account Activity**).
4. Pick your date range (e.g., all-time or YTD) and download the **CSV** file.
5. *(Optional)* You can use the `.csv` file directly in Stock Rug, or open it in Excel and **Save As `.xlsx`**.

### From the Robinhood Mobile App
1. Tap the **Account** icon → **Menu (`≡`)** → **Statements & History** → **Reports**.
2. Generate & download your **Activity Report** (`.csv` or `.xlsx`) to your phone's **Files / Downloads** folder.

### Expected Column Names
Your Robinhood export must contain these columns (exact Robinhood header format):
- **Required:** `Activity Date`, `Instrument`, `Description`, `Trans Code`, `Quantity`, `Price`, `Amount`
- **Optional:** `Process Date`, `Settle Date`

---

## How to Use Stock Rug

### 1. Desktop / Mobile App (`StockRug.exe` / `.dmg` / `.apk` / `.ipa`)
1. Launch **Stock Rug** (on Windows, if SmartScreen warns about an unsigned app, click **More info → Run anyway**).
2. On the **Home** screen, click **Robinhood**. *(Other brokerages show "Coming Soon" while in development.)*
3. Click **Choose / Upload Robinhood file** (or drag and drop your `.csv` / `.xlsx` file).
4. *(Desktop)* Confirm the **Output & Cache Folder** (defaults next to your file). *(Mobile saves automatically inside app storage.)*
5. Adjust options if desired:
   - **Monte Carlo Target:** e.g. `15%` or a dollar target like `5000`
   - **Simulation Paths:** default `10000`
   - **Risk-Free Rate (%):** default `4.0`
   - **Offline mode:** skip Yahoo Finance price/history fetches
   - **Skip AI analysis:** skip Risk, Monte Carlo, and ML Forecast sections
6. Click **Generate report** to explore interactive charts, tables, and AI blocks, or export to **Excel (`stock_report.xlsx`)**, **Interactive HTML (`report.html`)**, or **Markdown (`summary.md`)**.

### 2. Command-Line Tool (`stockrug-cli.exe`)
```powershell
# Full run (fetches live quotes & 7-year Yahoo Finance history)
.\windows\stockrug-cli.exe "C:\path\to\robinhood_activity.xlsx" -o "C:\path\to\output"

# Offline mode (uses cached prices / history only)
.\windows\stockrug-cli.exe "C:\path\to\robinhood_activity.csv" --offline -o "C:\path\to\output"

# Skip AI / simulation sections
.\windows\stockrug-cli.exe "C:\path\to\robinhood_activity.csv" --no-ai -o "C:\path\to\output"
```

Run `stockrug-cli.exe --help` to see all options (`--sheet`, `--prices`, `--history`, `--save-history`, `--target`, `--date`, `--sims`, `--rf`).

---

## Privacy & Data Handling
- All accounting, FIFO tax lots, contract metrics, simulations, and ML forecasts run **100% locally** on your device.
- Your brokerage files, balances, and transaction history are **never** uploaded anywhere.
- Only public ticker symbols and date ranges are requested from Yahoo Finance for market quotes and historical prices (disabled completely when **Offline mode** is enabled).
