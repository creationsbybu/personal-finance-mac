# Build Summary — Personal Finance Mac App

## What Was Built

A native macOS desktop app that wraps the existing Personal Finance Dashboard HTML file inside a Tauri v2 shell. The app is functionally identical to the browser-based version with two intentional changes: the Cowork meta block was removed, and the single Cowork API dependency was replaced with a native Rust backend command that calls the Anthropic API directly.

---

## Source

| Input | Description |
|-------|-------------|
| `personal-finance-dashboard/index.html` | ~2,500-line single-file dashboard (vanilla JS, Chart.js via CDN, all state in localStorage) |
| `mac-app-migration-plan.md` | Phase-by-phase migration spec |

---

## What Changed in the HTML (2 edits)

| Location | Change |
|----------|--------|
| Line 1 | Removed `<script type="application/json" id="cowork-artifact-meta">` block |
| `categorizeAI()` function | Replaced `window.cowork.askClaude(prompt, [])` with `window.__TAURI__.core.invoke('categorize_transactions', { prompt })` |

Everything else — all UI, all data logic, all localStorage persistence — migrated untouched.

---

## Rust Backend

**File:** `src-tauri/src/lib.rs`

One async Tauri command: `categorize_transactions(prompt: String) → Result<String, String>`

- Reads `ANTHROPIC_API_KEY` from the environment at call time
- POSTs to `https://api.anthropic.com/v1/messages` using `reqwest`
- Model: `claude-haiku-4-5-20251001`, max tokens: 2048
- Returns the first content block's text (the raw JSON category assignments)
- Returns a descriptive error string if the key is missing or the request fails

**Dependencies added to Cargo.toml:**
```toml
reqwest  = { version = "0.12", features = ["json"] }
tokio    = { version = "1",    features = ["full"] }
dotenvy  = "0.15"
```

`dotenvy::dotenv().ok()` is called at the top of `run()` so the `.env` file is loaded on every app start.

---

## App Configuration

**`tauri.conf.json` changes from scaffold defaults:**

| Field | Value |
|-------|-------|
| `productName` | `Personal Finance` |
| `identifier` | `com.bu.personalfinance` |
| `version` | `1.0.0` |
| `windows[0].title` | `Personal Finance` |
| `windows[0].width/height` | `1280 × 900` |
| `bundle.targets` | `["dmg", "app"]` |

---

## API Key Setup

The `.env` file at the project root is read by `dotenvy` on startup:

```
ANTHROPIC_API_KEY=sk-ant-...
```

The file is gitignored. The key is only used server-side (Rust), never exposed to the WebView.

---

## Bug Fixes Applied Post-Migration

Two bugs were found and fixed in the income source settings form. Both shared the same root cause: `oninput` handlers were calling `renderIncomeSourcesSettings()` on every keystroke, which destroyed and recreated the entire form DOM on each character typed, causing:

1. **Decimal input broken** — `parseFloat("5000.")` returns `5000` before the decimal is finished, then the re-render sets `value="5000"`, swallowing the decimal point.

2. **Deductions not saving** — tabbing between deduction fields triggered a full re-render that destroyed the focused element, making it nearly impossible to enter deduction amounts reliably.

**Fix:** Removed all mid-typing re-renders from the income source editor. Added three targeted helper functions:

- `updateGrossDraft(i, val)` — updates the draft gross amount and the `/mo` conversion display inline, no DOM rebuild
- `updateDedAmtDraft(i, di, val)` — updates a single deduction amount in the draft, no DOM rebuild
- `_refreshTakeHomeDisplay(i)` — recalculates and updates only the "Take-Home Monthly" span live

The full `renderIncomeSourcesSettings()` re-render now only fires when:
- Adding or removing a deduction row
- Changing the pay schedule dropdown
- Changing the source type (Base ↔ Variable)
- Saving (Save & Close)

---

## Build Output

```bash
npm run tauri build
```

```
src-tauri/target/release/bundle/dmg/Personal Finance_1.0.0_aarch64.dmg
src-tauri/target/release/bundle/macos/Personal Finance.app
```

First compile: ~30 seconds (404 Rust crates). Subsequent builds: ~5 seconds (incremental).

The build is unsigned. For distribution, code signing and notarization require an Apple Developer account ($99/year) and the environment variables documented in the migration plan.

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML/CSS/JS, Chart.js (CDN) |
| Desktop shell | Tauri v2 (Rust + WKWebView) |
| HTTP client | reqwest 0.12 |
| AI API | Anthropic Messages API (`claude-haiku-4-5`) |
| Persistence | WebView localStorage (automatic, no migration needed) |
| Packaging | macOS DMG + .app bundle |
