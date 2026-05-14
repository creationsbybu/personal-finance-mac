# Changelog

All notable changes to this project are documented here.

---

## [1.0.0] — 2025 (Initial Release)

### Added

#### Tauri v2 macOS Desktop App
- Scaffolded Tauri v2 project using vanilla JS template
- Configured `tauri.conf.json`: app name `Personal Finance`, bundle ID `com.bu.personalfinance`, version `1.0.0`, window size `1280×900`, DMG + .app bundle targets
- Set `withGlobalTauri: true` so `window.__TAURI__` is available globally in the WebView

#### Frontend
- Migrated `src/index.html` from the browser-based Cowork artifact (~2,745 lines, vanilla JS)
- Removed `<script type="application/json" id="cowork-artifact-meta">` block (Cowork-specific metadata, not needed in desktop context)
- Full UI and data logic migrated untouched — all localStorage persistence, budget dashboard, income tracking, goals, and CSV import work identically to the browser version

#### Rust Backend (`src-tauri/src/lib.rs`)
- Implemented `categorize_transactions` Tauri command — the only IPC bridge between the WebView and native Rust
- Command POSTs to `https://api.anthropic.com/v1/messages` using `reqwest`, model `claude-haiku-4-5-20251001`, max tokens 2048
- Returns raw JSON array of category assignments (`[{"index":0,"category":"Groceries"},...]`)
- Reads `ANTHROPIC_API_KEY` from environment at call time (never exposed to the WebView)
- Added dependencies to `Cargo.toml`: `reqwest 0.12` (json feature), `tokio 1` (full feature), `dotenvy 0.15`
- `dotenvy::dotenv().ok()` called at `run()` startup to load `.env` from project root

#### AI Categorization Integration
- Replaced `window.cowork.askClaude(prompt, [])` with `window.__TAURI__.core.invoke('categorize_transactions', { prompt })` in the `categorizeAI()` function
- `.env` file at project root holds `ANTHROPIC_API_KEY`; gitignored — key is only used server-side

#### Documentation
- Added `README.md` with setup instructions, architecture overview, and dev/build commands
- Added `BUILD-SUMMARY.md` with full migration record, bug fix details, and build output notes
- Added `CLAUDE.md` with codebase instructions, architecture, data model, and known quirks for AI-assisted development
- Documented DMG bundling workaround (Tauri bug with spaces in project path)

---

### Fixed

#### Income Source Editor — Decimal Input Bug
- **Problem:** `oninput` handlers called `renderIncomeSourcesSettings()` on every keystroke, destroying and recreating the entire form DOM on each character. `parseFloat("5000.")` collapses to `5000` mid-typing, so the decimal point was swallowed on re-render.
- **Fix:** Removed all mid-typing re-renders from the income source editor. Gross amount and deduction amount fields now use `oninput` to update `incomeSourcesDraft` and live displays only, with no DOM rebuild while typing.

#### Income Source Editor — Deductions Not Saving
- **Problem:** Same root cause as above — tabbing between deduction fields triggered a full re-render that destroyed the focused element, making it nearly impossible to enter deduction amounts reliably.
- **Fix:** Added three targeted helper functions that update only the relevant DOM nodes:
  - `updateGrossDraft(i, val)` — updates draft gross amount and the `/mo` conversion display inline
  - `updateDedAmtDraft(i, di, val)` — updates a single deduction amount in the draft
  - `_refreshTakeHomeDisplay(i)` — recalculates and updates only the "Take-Home Monthly" span live
- Full `renderIncomeSourcesSettings()` re-render now only fires on: add/remove deduction row, schedule change, source type change (Base ↔ Variable), and Save & Close

---

---

## [1.0.1] — 2026-05-14

### Changed

#### Income Card UI — Take-Home First
- Income card expand panel now shows **take-home** amounts prominently at the top (green, bold) rather than gross amounts
- Per-paycheck take-home and monthly take-home are the primary figures shown
- Gross amounts (per-paycheck and monthly) are still shown but de-emphasized (muted, reduced opacity) below the deductions detail

#### AI Categorization Error Handling
- Fixed crash when the error object thrown by `invoke` is not a standard `Error` instance (e.g. Tauri returns a plain string on command failure)
- Changed `e.message` to `e?.message ?? e` so the toast always shows a readable error string

### Fixed

#### Income Source Data Migration — `migrateIOSalaryRestore`
- Added a one-time migration that runs at app startup to correct income sources where gross and deduction amounts were stored at half their correct value due to a prior per-paycheck vs. monthly conversion bug
- Migration doubles `grossAmount` and all `deduction.amount` values on the first base income source, then stamps `fin_io_salary_restored` in localStorage so it never runs twice

---

---

## [1.0.2] — 2026-05-14

### Fixed

#### Budget Baseline — Income Displays Take-Home Instead of Gross
- Income card, pillar chart center, "% of Take-Home" column, and footer gap comparison now all correctly show the **net take-home** amount rather than the gross
- Root cause: `getTakeHomeForSource()` was subtracting zero deductions because the income source's deduction amounts had been corrupted by prior migration bugs
- Added `getEffectiveDeductions(s)` — falls back to `getSettings().deductions` (which itself falls back to `DEFAULT_SETTINGS`) when the income source's own deductions total zero
- `renderIncomeCard` updated to use `getEffectiveDeductions` for the deductions detail panel

#### Income Source Data — `migrateIOSalaryRescale`
- Added a one-time migration to correct income source data left in an inconsistent state by the prior `migrateIOSalaryRestore` migration
- The prior migration over-doubled the stored per-paycheck gross (biweekly), pushing monthly gross from $8,267.57 to $9,487.53; deduction amounts were also incorrect at $1,219.96 total
- Migration rescales `grossAmount` so `toMonthly()` returns the correct $8,267.57/month, and proportionally rescales all 6 deduction entries so they total $1,949.75/month, restoring take-home to $6,317.82
- Guard: only runs when the base biweekly income source's monthly gross is within $50 of the known-wrong value ($9,487.53); stamps `fin_io_salary_rescale` so it never re-runs

---

### Known Issues / Deferred

- DMG bundler fails when the project path contains spaces (Tauri bug) — workaround documented in `CLAUDE.md` and `BUILD-SUMMARY.md`
- Chart.js loads from CDN (`cdnjs.cloudflare.com`) — charts require internet access on first load; offline bundling not yet implemented
- Build is unsigned — code signing and notarization for distribution require an Apple Developer account
- `saveSettings()` and `renderDeductionsList()` exist in the JS but are dead code — the old Settings UI was replaced by the Income Sources section; kept to avoid breaking anything but never called
