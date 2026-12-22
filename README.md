# Stock Rug - Binary Releases

Compiled Stock Rug downloads and verification information. This repository contains binaries and package documentation only.

Project version at packaging: **0.2.0**. Individual executable versions, when available, are recorded separately in the build metadata.

Stock Rug is a local portfolio and Robinhood activity-analysis application for Windows, macOS, Android, and iOS. It provides FIFO tax-lot analysis, return and risk metrics, Monte Carlo projections, walk-forward forecasts, reconciliation checks, and Excel, HTML, or Markdown reports.

Your brokerage exports remain local. Online market data can be fetched for analysis, but no brokerage login or API key is required.

## Latest release: 0.2.0

| Platform | Download |
| --- | --- |
| Windows desktop | [StockRug-0.2.0-windows-x64.exe](windows/StockRug-0.2.0-windows-x64.exe) |
| Windows CLI | [stockrug-cli-0.2.0-windows-x64.exe](windows/stockrug-cli-0.2.0-windows-x64.exe) |
| macOS desktop | [StockRug-0.2.0-macos-universal.dmg](macos/StockRug-0.2.0-macos-universal.dmg) |
| macOS CLI | [stockrug-cli-0.2.0-macos-universal](macos/stockrug-cli-0.2.0-macos-universal) |
| Android | [StockRug-0.2.0.apk](android/StockRug-0.2.0.apk) |

## Available downloads

| Platform | Download | Status |
| --- | --- | --- |
| Windows | [StockRug-0.2.0-windows-x64.exe](windows/StockRug-0.2.0-windows-x64.exe)<br>[stockrug-cli-0.2.0-windows-x64.exe](windows/stockrug-cli-0.2.0-windows-x64.exe) | Available; see build metadata |
| macOS | [StockRug-0.2.0-macos-universal.dmg](macos/StockRug-0.2.0-macos-universal.dmg)<br>[stockrug-cli-0.2.0-macos-universal](macos/stockrug-cli-0.2.0-macos-universal) | Available; universal build for Intel and Apple Silicon |
| Linux | No package available | Not yet available |
| Android | [StockRug-0.2.0.apk](android/StockRug-0.2.0.apk) | Release APK from GitHub Actions |
| iOS | [StockRug-0.1.0-ios-simulator-core.a](ios/StockRug-0.1.0-ios-simulator-core.a) | Simulator core only; not an installable iPhone app |

The Windows downloads are standalone executables, not installers. They require Microsoft Edge WebView2 Runtime for the desktop app. Download the actual executable using GitHub's download/raw-file control, not the HTML preview page.

Only Robinhood-style activity exports are supported in this package. Other brokerage integrations are not available.

## How to install

### Windows (desktop app and CLI)
1. Download [`windows/StockRug-0.2.0-windows-x64.exe`](windows/StockRug-0.2.0-windows-x64.exe) (desktop app) and/or [`windows/stockrug-cli-0.2.0-windows-x64.exe`](windows/stockrug-cli-0.2.0-windows-x64.exe) (CLI) using GitHub's **Raw** / **Download** button.
2. No installer or Rust/Python runtime is needed — run the versioned desktop EXE directly *(Windows 11 includes Edge WebView2; Windows 10 requires Microsoft Edge WebView2 Runtime)*.
3. If Windows SmartScreen warns about an unrecognized publisher, verify the SHA-256 hash below first, then click **More info → Run anyway** only if you trust the download.

### Android (`StockRug-0.2.0.apk`)
- **Option 1 — Install directly on your phone:**
  1. Download [StockRug-0.2.0.apk](android/StockRug-0.2.0.apk) on your Android device.
  2. Tap the `.apk` file in your **Downloads / Files** app.
  3. If prompted, enable **Allow from this source** (*Install unknown apps*), then tap **Install**.
- **Option 2 — Install from a computer via USB (`adb`):**
  1. On your phone, enable **Developer options** (*Settings → About phone → tap Build number 7 times*), then turn on **USB debugging** (*Settings → System → Developer options*).
  2. Connect your phone via a data USB cable and tap **Allow** on the *"Allow USB debugging?"* prompt.
  3. Run from the repository root:
     ```powershell
     adb install -r .\android\StockRug-0.2.0.apk
     ```

### macOS and iOS
- **macOS desktop app (Intel and Apple Silicon):**
  1. Download [StockRug-0.2.0-macos-universal.dmg](macos/StockRug-0.2.0-macos-universal.dmg), open it, and drag **Stock Rug.app** into **Applications**.
  2. Because the build is not Apple Developer ID notarized, macOS Gatekeeper may show *"unidentified developer"* / *"Apple could not verify..."*. To allow it after verifying the download:
     - **Via System Settings:** Try opening **Stock Rug** once, click **Done**, then go to **System Settings → Privacy & Security → Security** and click **Open Anyway**.
     - **Via Terminal (works on all macOS versions, including Sequoia):**
       ```bash
       xattr -cr "/Applications/Stock Rug.app"
       ```
       Signing/notarization has not been verified as part of this documentation update.
- **macOS CLI:** Download [stockrug-cli-0.2.0-macos-universal](macos/stockrug-cli-0.2.0-macos-universal), then run from the download directory:
  ```bash
  chmod +x ./stockrug-cli-0.2.0-macos-universal
  ./stockrug-cli-0.2.0-macos-universal --help
  ./stockrug-cli-0.2.0-macos-universal "/path/to/activity.csv" --out "./reports"
  ```
- **iOS (`.ipa`):** Device IPAs require a valid signing certificate and matching provisioning profile; ad-hoc builds are limited to registered devices. A simulator-core `.a` file is not an installable app. TestFlight/App Store upload is not configured by the source workflows.

The links above select the current versioned Actions outputs. Older macOS filenames may remain in the repository; they are not the recommended downloads for this build.

## Verify your download

Check each executable's signing status in [BUILD-INFO.json](BUILD-INFO.json). Files marked `NotSigned` are unsigned; `NotCheckedOnThisHost` is not a signature verification. Review their origin and verify their SHA-256 hashes before running them. Do not disable Windows security protections; run a downloaded program only if you trust its publisher.

For Windows packages, run from the repository or extracted download root:

```powershell
Get-FileHash .\windows\StockRug-0.2.0-windows-x64.exe, .\windows\stockrug-cli-0.2.0-windows-x64.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Compare each computed hash with the matching entry in [SHA256SUMS.txt](SHA256SUMS.txt). Hashes are case-insensitive. A mismatch means the file differs from the documented download; do not run it.

Checksums verify file integrity, not publisher identity, and do not replace code signing. Obtain the checksum manifest from a trusted copy of this repository.

[BUILD-INFO.json](BUILD-INFO.json) records executable sizes, hashes, architecture, signing status, and file timestamps. Its source checkout commit was observed when packaging; the binaries do not embed a build commit. File timestamps are not cryptographic build provenance or a reproducibility guarantee. Dirty checkout state and unavailable Git information are recorded explicitly.

## Analysis features

- 101 portfolio insights, equity positions, income, fees, and contract activity.
- FIFO tax-lot analysis and indicative wash-sale / harvesting flags.
- Time-weighted and money-weighted returns, SPY comparisons, and cash-flow-adjusted drawdown.
- Portfolio risk metrics using valid overlapping returns rather than zero-filled missing prices.
- Monte Carlo horizons, optional cash inclusion, terminal-loss and intraperiod-drawdown thresholds.
- Walk-forward forecasts with past-only calibration, training-only baselines, Brier scores, and reliability tables.
- Analysis-quality checks, dollar-profit attribution, optional brokerage reconciliation, and sector/ETF look-through metadata.
- Excel, interactive HTML, and Markdown exports.

Results depend on input completeness, pricing coverage, and model assumptions. Dollar-profit contributions are not percentage-return attribution. Open derivative market values are unavailable. Tax flags are analytical estimates, not a tax filing calculation; forecasts and simulations are not investment recommendations.

## Prepare your Robinhood activity export

### Generate and download the CSV

In the Robinhood US app or website:

1. Open **Account**. In the mobile app, open **Menu** (three bars); on the website, skip this step.
2. Navigate to **Reports and statements > Reports**.
3. Choose **Generate new report**.
4. Select the account and date range, then generate the report.
5. When Robinhood notifies you that it is ready, return to **Reports** and download the **CSV**. Robinhood says this usually takes about two hours, but can take up to 24 hours.

Official instructions: [Robinhood: Finding your reports and statements](https://robinhood.com/us/en/support/articles/reports-and-statements/).

Choose an **account activity report**, not a monthly PDF statement, tax document, or screenshot. Robinhood's US activity reports exclude crypto, futures, and spending-account activity.

### Choose the right history for StockRug

- Export the account's full available history, starting before its first deposit or position, through your intended analysis date. A report containing only recent trades can omit the original purchases behind current holdings.
- Analyze accounts separately. Do not combine accounts or overlapping exports: duplicate transactions can distort holdings, cash, and profit.
- If earlier history is unavailable or holdings were transferred in without complete acquisition records, review **Data checks** and reconciliation before relying on balances or cost basis.

### Open the file in StockRug

Save the downloaded CSV somewhere accessible, such as **Downloads**. In StockRug, select **Robinhood**, choose the activity file, and generate the report. On Android, use the file picker to select the downloaded CSV.

Use the original CSV directly; no Robinhood password or API key is needed in StockRug. Do not rename columns or remove transaction rows. You can also save it as Excel without changing column names. Supported formats are `.csv`, `.xlsx`, `.xlsm`, and `.xls`.

Required columns:

`Activity Date`, `Instrument`, `Description`, `Trans Code`, `Quantity`, `Price`, `Amount`

Optional columns: `Process Date`, `Settle Date`.

Blank amounts are accepted on supported non-cash events, including stock splits. The standard Robinhood disclaimer footer is ignored. Malformed transaction records produce row-numbered errors rather than being silently omitted.

Opening cash and positions are assumed to be zero. Incomplete exports can produce incorrect balances; use the reconciliation checks when possible.

## Desktop app (Windows package)

1. Verify the download, then open [StockRug-0.2.0-windows-x64.exe](windows/StockRug-0.2.0-windows-x64.exe).
2. Choose **Robinhood** and select or drop an activity export.
3. Confirm the output folder; on desktop it normally defaults to a folder beside the selected activity file.
4. Set the target, simulation paths, risk-free rate, analysis date, horizon, cash inclusion, and loss/drawdown threshold as needed.
5. Use **Optional history, reconciliation, and exposure data** for local supplementary files.
6. Select **Generate report** and follow the live stages and elapsed time. Check **Data checks** before interpreting results. Use **Export report** for Excel, Web report, or Markdown; **New analysis** returns to setup. The sun/moon icon toggles dark mode. Hover, focus, or tap a ? for metric explanations.

The default simulation uses 10,000 paths and a 42-calendar-day horizon. Simulated dates count weekdays, not exchange holidays. Reported sampling intervals do not include market-model uncertainty.

The desktop app automatically enables Yahoo fetching and risk/simulation/forecast analysis; it no longer has Offline mode or Skip AI checkboxes. The CLI retains `--offline` and `--no-ai`. Offline valuation analysis needs supplied prices/history; cached Yahoo exposure metadata may still be used. Missing data does not mean zero risk.

## Command-line tool

Run from the download root:

```powershell
# Online quotes and historical analysis
.\windows\stockrug-cli-0.2.0-windows-x64.exe "C:\path\to\activity.csv" --out "C:\path\to\reports"

# Offline accounting-only run
.\windows\stockrug-cli-0.2.0-windows-x64.exe "C:\path\to\activity.csv" --offline --no-ai --out "C:\path\to\reports"

# Offline analysis with explicitly supplied daily history
.\windows\stockrug-cli-0.2.0-windows-x64.exe "C:\path\to\activity.csv" --offline --history "C:\path\to\history.csv" --out "C:\path\to\reports"

# Inspect all supported options
.\windows\stockrug-cli-0.2.0-windows-x64.exe --help
```

Options include `--sheet`, `--prices`, `--history`, `--save-history`, `--target`, `--date`, `--sims`, `--rf`, `--as-of`, `--include-cash`, `--loss-limit`, `--snapshot`, and `--exposures`.

The default CLI output directory is `output/<input filename without extension>`, relative to the working directory. `--out` overrides it. Outputs are `stock_report.xlsx`, `report.html`, and `summary.md`.

### Optional supplementary data

- **Prices:** CSV/Excel with `Ticker,Price`; assumed to match the selected analysis date.
- **Daily history:** CSV/Excel with `Date` and one price column per ticker, including `SPY` for benchmark comparisons. Use a consistent adjustment basis; future observations are excluded by the analysis date.
- **Snapshot:** CSV with `Ticker,Shares,CostBasis,Value,AsOf`. Include a `CASH` row; dates must match the analysis date. Equity value is optional; shares and cost basis are required.
- **Exposure metadata:** CSV with `Fund,Underlying,Sector,Weight,AsOf`. Weights are decimals from 0 to 1 and cannot sum above 1 per source holding. Direct stocks use identical fund/underlying tickers and weight 1. Unknown allocations remain unmapped rather than being guessed.

Stock sectors and ETF sector allocations/top holdings are fetched automatically from Yahoo Finance when available. Company-holdings coverage can be partial even when sector allocations are known; missing exposure stays unknown. Metadata is cached for seven days, with stale-cache fallback labeled. Retrieval dates are not holdings dates; historical reports exclude cache entries fetched after the analysis date. The exposure CSV is an optional override, not required. Brokerage reconciliation still needs your personal snapshot: Yahoo does not know your account balances. Without a snapshot, Not reconciled is informational, not an analysis failure.

## Privacy

Accounting, analytics, simulations, and forecasts run locally. In the current build, brokerage activity files are not uploaded to a service. Online mode sends ticker symbols to Yahoo Finance for market data; offline mode disables those requests.

Exports, cached market data, and output files remain on disk until you remove them. They may contain sensitive portfolio information; review reports before sharing them. External LLM integrations are not active in this package.

## License and support

Distributed under the [Apache License, Version 2.0](LICENSE). Third-party components retain their respective licenses.

Report issues through the Issues tab of this binary repository. Include the version, platform, steps, and error text, but do not attach private brokerage exports or credentials.

## Frequently asked questions

### Is my brokerage data uploaded?

No. Accounting, analytics, simulations, forecasts, and report generation run locally. The app can fetch public ticker and market data from Yahoo Finance, but it does not require a brokerage password or API key.

### Why does Windows show an unknown publisher warning?

Some Windows builds are not yet signed with a publisher certificate. Verify the SHA-256 checksum, confirm you downloaded it from this repository, and only run it if you trust the source.

### How do I update an Android APK?

Install the new APK over the existing app when it uses the same Android signing key:

```powershell
adb install -r .\android\StockRug-0.2.0.apk
```

If Android reports `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, uninstall the existing app before installation. This can remove local app data.

### What formats are supported?

Robinhood account activity exports in CSV and spreadsheet formats are supported. Reports can be exported as Excel, interactive HTML, and Markdown.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release summaries.
