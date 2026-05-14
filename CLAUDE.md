# CLAUDE.md — Personal Finance macOS App

## What this is

A Tauri v2 macOS desktop app wrapping a single-file personal finance dashboard. The frontend is `src/index.html` (~2,745 lines, vanilla JS). The Rust backend has one command: `categorize_transactions`, which calls the Anthropic API to auto-categorize imported bank transactions.

Migrated from a Cowork browser artifact. Only two lines of the original HTML were changed — see BUILD-SUMMARY.md for the full record.

---

## Running the app

```bash
# Always source cargo first — it's not in the default shell PATH
source "$HOME/.cargo/env"

# Dev mode (hot-reloads on HTML changes)
cd "/Users/brunagomes/Documents/Claude/Projects/personal finance/personal-finance-mac"
npm run tauri dev

# Production DMG
npm run tauri build
# → src-tauri/target/release/bundle/dmg/Personal Finance_1.0.0_aarch64.dmg
```

## Environment

- `.env` at the project root holds `ANTHROPIC_API_KEY`. Loaded by `dotenvy` at Rust startup.
- Without the key, everything works except the AI Categorize button in CSV import.
- The `.env` file is gitignored.

---

## Architecture

```
src/index.html                  ← entire frontend: UI, logic, localStorage R/W
src-tauri/src/lib.rs            ← Rust: categorize_transactions command
src-tauri/src/main.rs           ← entry point (calls lib::run())
src-tauri/tauri.conf.json       ← app name, bundle ID, window size, DMG target
src-tauri/Cargo.toml            ← deps: tauri, reqwest, tokio, dotenvy, serde_json
```

**There is no build step for the frontend.** Tauri serves `src/` directly as static files. Edit `src/index.html` and the dev window reloads.

**`withGlobalTauri: true`** is set in `tauri.conf.json`, which means `window.__TAURI__` is available globally in the WebView without any npm imports.

---

## Calling Rust from JS

```javascript
// The only IPC call in the app (in categorizeAI() function, ~line 1672)
const { invoke } = window.__TAURI__.core;
const resStr = await invoke('categorize_transactions', { prompt });
```

The Rust command signature:
```rust
#[tauri::command]
async fn categorize_transactions(prompt: String) -> Result<String, String>
```

Returns the raw text of Claude's response (expected to be a JSON array like `[{"index":0,"category":"Groceries"},...]`).

---

## Data model

All persistence is `localStorage` in the Tauri WebView. Keys are `fin_` prefixed.

| Key | Contents |
|-----|----------|
| `fin_income_sources` | Array of income sources (base + variable). Base sources have `grossAmount` (per-paycheck), `schedule`, `deductions[]`, `lastPaycheck`, `_paycheckMode: true` |
| `fin_settings` | Legacy: `{grossMonthly, deductions[]}`. Still read by `getDefaultIncomeSources()` as fallback when `fin_income_sources` doesn't exist |
| `fin_baselines` | Budget baseline versions |
| `fin_active_baseline` | ID of active baseline |
| `fin_{year}_{month}` | Monthly transactions (e.g. `fin_2026_05`) |
| `fin_goals` | Savings goals and debt tracker |
| `fin_pillars` | Pillar configs (Needs/Wants/Savings/Debt) |
| `fin_merchant_memory` | AI categorization memory per merchant name |

**Important:** `grossAmount` in `fin_income_sources` is stored as the **per-paycheck** amount (not monthly). The `_paycheckMode: true` flag indicates this. `getTakeHomeForSource()` uses `toMonthly(grossAmount, schedule)` to convert, then subtracts monthly deduction amounts.

---

## Known quirks and gotchas

### Income source editor — re-render pattern
The income source settings form (`renderIncomeSourcesSettings()`) re-renders the entire DOM when called. This was causing bugs where typing in number fields lost focus and dropped decimals. Fixed by:
- Gross amount + deduction amount fields: use `oninput` to update `incomeSourcesDraft` and live displays only — no DOM re-render while typing
- Full `renderIncomeSourcesSettings()` re-render only fires on: add/remove deduction, schedule change, type change, save
- Helper functions: `updateGrossDraft(i, val)`, `updateDedAmtDraft(i, di, val)`, `_refreshTakeHomeDisplay(i)`

Do not add `renderIncomeSourcesSettings()` back to number `oninput` handlers — it breaks decimal input.

### `_paycheckMode` migration
`getIncomeSources()` contains a migration path that converts sources where `_paycheckMode` is falsy from monthly gross to per-paycheck gross. This runs once and stamps `_paycheckMode: true`. `saveIncomeSources()` also stamps it. If you see income values doubled or halved, check whether `grossAmount` is being treated as monthly vs per-paycheck.

### `saveSettings()` is dead code
`saveSettings()` and `renderDeductionsList()` in the JS still exist but are never called — the old gross/deductions Settings UI was replaced by the Income Sources section. Do not wire these back up; use `saveIncomeSourcesSettings()` instead.

### Chart.js loads from CDN
The dashboard requires internet access to render charts on first load (Chart.js is `cdnjs.cloudflare.com`). If offline support is needed, bundle it locally.

### DMG bundling fails due to space in project path

`npm run tauri build` compiles and packages the `.app` successfully but fails on the DMG step with `failed to run bundle_dmg.sh`. This is a Tauri bug — the bundler script doesn't handle spaces in the project path. The `.app` is fully built. Create the DMG manually after the build:

```bash
hdiutil create \
  -volname "Personal Finance" \
  -srcfolder "src-tauri/target/release/bundle/macos/Personal Finance.app" \
  -ov -format UDZO \
  "src-tauri/target/release/bundle/dmg/Personal Finance_1.0.0_aarch64.dmg"
```

### Cargo is not in the default PATH
When running npm scripts or any Rust toolchain command, prepend:
```bash
source "$HOME/.cargo/env"
```
Or set it permanently in `~/.zshrc`.

---

## What's been built / current state

- [x] Tauri v2 project scaffolded (vanilla JS template)
- [x] `src/index.html` copied from source, Cowork meta block removed
- [x] `window.cowork.askClaude()` replaced with Tauri `invoke('categorize_transactions')`
- [x] Rust `categorize_transactions` command implemented
- [x] `reqwest`, `tokio`, `dotenvy` added to Cargo.toml
- [x] `tauri.conf.json` configured: app name, bundle ID `com.bu.personalfinance`, 1280×900 window, DMG target
- [x] `.env` with `ANTHROPIC_API_KEY`, gitignored
- [x] Dev build compiles clean and launches
- [x] Income source editor decimal input bug fixed
- [x] Income source editor re-render-on-type bug fixed (take-home now updates live)
- [x] README.md and BUILD-SUMMARY.md written

## Open / next steps

- [ ] Build and test the production DMG (`npm run tauri build`)
- [ ] Import browser data via Settings → Backup → Import JSON
- [ ] Phase 3 from migration plan (optional): native file dialogs, macOS menu bar, custom app icon
- [ ] Code signing + notarization for distribution (requires Apple Developer account)
