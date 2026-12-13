# Stock Rug - Binary Releases

Compiled Stock Rug downloads and verification information. This repository contains binaries and package documentation only.

Project version at packaging: **0.1.0**. Individual executable versions, when available, are recorded separately in the build metadata.

## Available downloads

| Platform | Download | Status |
| --- | --- | --- |
| Windows | [StockRug.exe](windows/StockRug.exe)<br>[stockrug-cli.exe](windows/stockrug-cli.exe) | Available; see build metadata |
| macOS | No package available | Not yet available |
| Linux | No package available | Not yet available |
| Android | No package available | Not yet available |
| iOS | No package available | Not yet available |

The Windows downloads are standalone executables, not installers. They require Microsoft Edge WebView2 Runtime for the desktop app. Download the actual executable using GitHub's download/raw-file control, not the HTML preview page.

Only Robinhood-style activity exports are supported in this package. Other brokerage integrations are not available.

## Verify your download

Check each executable's signing status in [BUILD-INFO.json](BUILD-INFO.json). Files marked `NotSigned` are unsigned; `NotCheckedOnThisHost` is not a signature verification. Review their origin and verify their SHA-256 hashes before running them. Do not disable Windows security protections; run a downloaded program only if you trust its publisher.

For Windows packages, run from the repository or extracted download root:

```powershell
Get-FileHash .\windows\StockRug.exe, .\windows\stockrug-cli.exe -Algorithm SHA256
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

Download a complete account activity CSV from Robinhood's reporting area. Menu names may vary. Use the CSV directly, or save it as Excel without changing column names. Supported formats are `.csv`, `.xlsx`, `.xlsm`, and `.xls`.

Required columns:

`Activity Date`, `Instrument`, `Description`, `Trans Code`, `Quantity`, `Price`, `Amount`

Optional columns: `Process Date`, `Settle Date`.

Blank amounts are accepted on supported non-cash events, including stock splits. The standard Robinhood disclaimer footer is ignored. Malformed transaction records produce row-numbered errors rather than being silently omitted.

Opening cash and positions are assumed to be zero. Incomplete exports can produce incorrect balances; use the reconciliation checks when possible.

## Desktop app (Windows package)

1. Verify the download, then open `windows/StockRug.exe`.
2. Choose **Robinhood** and select or drop an activity export.
3. Confirm the output folder; on desktop it normally defaults to a folder beside the selected activity file.
4. Set the target, simulation paths, risk-free rate, analysis date, horizon, cash inclusion, and loss/drawdown threshold as needed.
5. Use **Optional history, reconciliation, and exposure data** for local supplementary files.
6. Select **Generate report**. Check **Analysis quality & assumptions** before interpreting results, then explore or export the report.

The default simulation uses 10,000 paths and a 42-calendar-day horizon. Simulated dates count weekdays, not exchange holidays. Reported sampling intervals do not include market-model uncertainty.

**Offline mode** disables Yahoo Finance requests. It does not automatically restore prices or history from the online cache. Supply local prices/history for valuation-dependent analysis; otherwise unavailable metrics remain unavailable. **Skip AI analysis** skips risk analytics, Monte Carlo, and ML forecasts.

## Command-line tool

Run from the download root:

```powershell
# Online quotes and historical analysis
.\windows\stockrug-cli.exe "C:\path\to\activity.csv" --out "C:\path\to\reports"

# Offline accounting-only run
.\windows\stockrug-cli.exe "C:\path\to\activity.csv" --offline --no-ai --out "C:\path\to\reports"

# Offline analysis with explicitly supplied daily history
.\windows\stockrug-cli.exe "C:\path\to\activity.csv" --offline --history "C:\path\to\history.csv" --out "C:\path\to\reports"

# Inspect all supported options
.\windows\stockrug-cli.exe --help
```

Options include `--sheet`, `--prices`, `--history`, `--save-history`, `--target`, `--date`, `--sims`, `--rf`, `--as-of`, `--include-cash`, `--loss-limit`, `--snapshot`, and `--exposures`.

The default CLI output directory is `output/<input filename without extension>`, relative to the working directory. `--out` overrides it. Outputs are `stock_report.xlsx`, `report.html`, and `summary.md`.

### Optional supplementary data

- **Prices:** CSV/Excel with `Ticker,Price`; assumed to match the selected analysis date.
- **Daily history:** CSV/Excel with `Date` and one price column per ticker, including `SPY` for benchmark comparisons. Use a consistent adjustment basis; future observations are excluded by the analysis date.
- **Snapshot:** CSV with `Ticker,Shares,CostBasis,Value,AsOf`. Include a `CASH` row; dates must match the analysis date. Equity value is optional; shares and cost basis are required.
- **Exposure metadata:** CSV with `Fund,Underlying,Sector,Weight,AsOf`. Weights are decimals from 0 to 1 and cannot sum above 1 per source holding. Direct stocks use identical fund/underlying tickers and weight 1. Unknown allocations remain unmapped rather than being guessed.

Reconciliation and sector/ETF look-through require your own supplementary data; they are not automatically downloaded. Use the supplementary CSV column names above and inspect the report's analysis-quality checks.

## Privacy

Accounting, analytics, simulations, and forecasts run locally. In the current build, brokerage activity files are not uploaded to a service. Online mode sends ticker symbols to Yahoo Finance for market data; offline mode disables those requests.

Exports, cached market data, and output files remain on disk until you remove them. They may contain sensitive portfolio information; review reports before sharing them. External LLM integrations are not active in this package.

## License and support

Distributed under the [Apache License, Version 2.0](LICENSE). Third-party components retain their respective licenses.

Report issues through the Issues tab of this binary repository. Include the version, platform, steps, and error text, but do not attach private brokerage exports or credentials.
