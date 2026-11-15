# Codcel Desktop — Release Notes

A running log of what's new in each Codcel Desktop release.
For binary downloads, see the [README](./README.md) or visit the [releases page](https://github.com/codcel-io/codcel-app/releases).

---

## release-0.1.10
_The "right time, right place" release._

Codcel Desktop 0.1.10 makes results come out right wherever and whenever your model runs. Generated code can now format numbers, dates, currencies and errors for **77 locales**. `NOW()` and `TODAY()` read **local time** instead of UTC, and workbooks saved with Excel's **1904 date system** are now read correctly. Before, every date in a 1904 workbook was four years out.

### New Features
- **Locale settings** — Pick a locale such as `de-DE` in Settings, and the language, region, separators and currency symbol are set in one go. `TEXT` outputs month and day names in that language, `DOLLAR` puts the currency symbol where the locale does (`1.234,56 €`), and error values can read `#WERT!` or `#VALEUR!`.
- **Timezone setting** — `NOW()` and `TODAY()` follow the timezone you choose, or the machine's local zone if you leave it blank, which is what Excel does.
- **1904 date system support** — A new **Date System** setting (Automatic / 1900 Windows / 1904 Mac) reads the date system from the workbook by default, or lets you force one. 1904 workbooks are converted correctly as they are loaded.
- **New functions** — `HSTACK`, `VSTACK`, `ISLOGICAL` and `PERCENTOF`.

### Improvements
- **More accurate numbers** — `SUM` uses compensated summation, so long columns with very large and very small values no longer drift from Excel's total. The rate functions (`IRR`, `XIRR`, `RATE`, `YIELD` and others) share one method for finding the answer, and the normal-distribution family shares one implementation. `VLOOKUP` and `HLOOKUP` handle wildcards, letter case and approximate matching the way Excel does.
- **More robust engines** — A malformed input now returns an error instead of crashing the generated program.
- **Better generated projects** — Generated servers keep the workbook's rounding and date settings when they format a response in the caller's language. WebAssembly builds are smaller, and Dioxus web projects build again on macOS.
- All new settings are translated into all ten app languages.

[Download release-0.1.10 →](https://github.com/codcel-io/codcel-app/releases/tag/release-0.1.10)

---

## release-0.1.9
_The "open, published & reproducible" release._

Codcel Desktop 0.1.9 adds a review step for your workbook's inputs and outputs. The calculation engines are now published on crates.io under a permissive open-source licence.

### New Features
- **Inputs & Outputs view** — A new step between Business Specs and Generate Project lists every input and output the generated code will expose. You can include or exclude each one, rename it, and set an input to Required, Default or Extra, all without editing the spreadsheet.
- **Auto-detect** — Suggests inputs and outputs for cells that aren't marked yet. Your existing `*I*` / `*O*` markers always take priority. Selections are saved to `codcel-io.toml` in the project folder.
- **Engines on crates.io** — Generated Rust projects depend on exact, published engine versions, so they build without git access and their results can't change when someone runs `cargo update`.

### Improvements
- **MIT OR Apache-2.0** — The four engine crates are relicensed with no commercial carve-outs.
- **Up-to-date packages** — Generated projects use current dependency versions, including Dioxus 0.7.10 and jni 0.22.
- **Fixed sharded Parquet tables** — Queries on Parquet tables split across several files now assemble their rows correctly.

[Download release-0.1.9 →](https://github.com/codcel-io/codcel-app/releases/tag/release-0.1.9)

---

## release-0.1.8
_The "work with whole tables" release._

Codcel Desktop 0.1.8 moves past single-cell inputs and outputs. You can now feed whole cell **ranges** into a transpiled model, spill **2-D array results** the way Excel's dynamic arrays do, and use Excel's full family of **database functions** — all with sharper error handling and cleaner generated code across every target language.

### New Features
- **Range inputs** — Define inputs as ranges (e.g. `A5:B25`), not just single cells, so one transpiled function can take an entire table of inputs at once.
- **Dynamic arrays & spill ranges** — Formulas that produce a range of results now transpile and evaluate correctly, tracking how values spill across a 2-D region just like Excel.
- **Database functions** — Excel's D-function family (`DGET`, `DSUM`, `DCOUNT`, `DAVERAGE`, `DMAX`, `DMIN` and the rest) is now transpiled and supported in the calculation engine, letting a formula query a labelled table by criteria.

### Improvements
- **New information functions** — `ERROR.TYPE` and `ISNA` let you identify specific errors and tell failed lookups apart from other formula errors.
- **Sharper error handling** — `IFERROR` over a 2-D range now expands per-cell fallback correctly, and errors from database functions are picked up by `ISERROR`, `ISERR` and `ERROR.TYPE`.
- **Cleaner generated code** — Language-specific fixes across Java, C#, Visual Basic, WASM and the Dioxus desktop templates, plus correct string arrays in every target language.

[Download release-0.1.8 →](https://github.com/codcel-io/codcel-app/releases/tag/release-0.1.8)

---

## release-0.1.7

_The "bring your data in" release._

Codcel Desktop 0.1.7 makes it dramatically easier to work with the data that lives **outside** your spreadsheets. You can now open Parquet and CSV files directly inside the app, upload Parquet datasets into your projects, and generate Python interfaces for both desktop and web clients — all without leaving Codcel.

### New Features

- **View Parquet File** — Open any `.parquet` file straight inside Codcel Desktop and browse its contents. No more bouncing between tools just to peek at your columnar data — preview schemas, scan rows, and confirm your inputs are exactly what you expect before you transpile.
- **View CSV File** — Inspect CSV files in-app with the same smooth workflow. Great for sanity-checking inputs, spotting bad rows, and making sure your spreadsheet logic is being fed the right data.
- **Parquet upload & read** — Upload Parquet files into your project and have Codcel read them as first-class data sources. Your generated code can now be backed by real Parquet datasets, so the same Excel logic that powered a prototype can scale up to production-sized data without rewriting a thing.

### New Generators

- **Codcel Excel Python Interface** — Generates an Excel workbook that keeps Excel as the **frontend** while delegating every calculation to a Codcel-generated Python library under the hood. Cells call into Python through VBA and xlwings, so your users keep the spreadsheet they already know and love — but the formulas they're hitting are now real, tested, version-controlled Python code instead of fragile sheet logic.
- **Codcel Excel Web Client Python Interface** — Same idea, but the Excel frontend talks to a Codcel-generated web service instead of a local library. VBA and xlwings wire Excel up to a Python web client that calls your Codcel API, so a single workbook on a user's laptop can be powered by a centrally-deployed service. Update the math once on the server and every Excel user gets it instantly — no redistributing spreadsheets, no version drift.

### Improvements

- Various minor bug fixes and stability improvements.

[Download release-0.1.7 →](https://github.com/codcel-io/codcel-app/releases/tag/release-0.1.7)

---

## release-0.1.5

The initial public release of Codcel Desktop.

[Download release-0.1.5 →](https://github.com/codcel-io/codcel-app/releases/tag/release-0.1.5)
