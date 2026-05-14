# Personal Finance — macOS App

A native macOS app wrapping the Personal Finance Dashboard. All budget data is stored locally on your machine via WebView localStorage.

---

## Requirements

- macOS 12+
- [Rust](https://rustup.rs/) (installs via `rustup`)
- Node.js 18+
- Xcode Command Line Tools (`xcode-select --install`)

---

## Development

### 1. Set your Anthropic API key

Open `.env` in the project root and paste your key:

```
ANTHROPIC_API_KEY=sk-ant-...
```

This enables the **AI Categorize** button in the CSV import screen. Everything else works without it.

### 2. Install dependencies

```bash
npm install
```

### 3. Run the app in dev mode

```bash
source "$HOME/.cargo/env"
npm run tauri dev
```

The app window opens automatically. Changes to `src/index.html` hot-reload in the window.

---

## Building the DMG

```bash
source "$HOME/.cargo/env"
npm run tauri build
```

Output locations:
```
src-tauri/target/release/bundle/dmg/Personal Finance_1.0.0_aarch64.dmg
src-tauri/target/release/bundle/macos/Personal Finance.app
```

Drag `Personal Finance.app` to `/Applications` or share the `.dmg`.

> **Note:** The build is unsigned. macOS will show a Gatekeeper warning on first launch. Right-click → Open to bypass it.

### Universal binary (Apple Silicon + Intel)

```bash
rustup target add x86_64-apple-darwin
npm run tauri build -- --target universal-apple-darwin
```

---

## Data & Backups

All data lives in the app's local WebView storage — it is **not** synced to iCloud or any cloud service.

**Export a backup regularly:**
Settings → Backup → Export JSON

To restore: Settings → Backup → Import JSON

To migrate data from the browser version of the dashboard: export from the browser, import into the app.

---

## AI Categorization

The **Categorize with AI** button in the CSV import screen calls the Anthropic API via a native Rust backend command. It sends up to 80 uncategorized transaction descriptions to `claude-haiku-4-5` and returns category assignments.

The API key is loaded from `.env` at startup. It is never sent to or stored by anyone other than Anthropic.

---

## Project Structure

```
personal-finance-mac/
├── src/
│   └── index.html           # Dashboard UI (all JS, CSS, and logic)
├── src-tauri/
│   ├── src/
│   │   ├── main.rs          # App entry point
│   │   └── lib.rs           # Rust backend — categorize_transactions command
│   ├── Cargo.toml           # Rust dependencies
│   ├── tauri.conf.json      # App config (name, bundle ID, window size)
│   ├── build.rs             # Tauri build script
│   └── icons/               # App icons (all sizes)
├── .env                     # ANTHROPIC_API_KEY (gitignored)
├── .gitignore
└── package.json
```
