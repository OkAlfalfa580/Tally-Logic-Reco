# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

**Tally ↔ Logic Reconciliation** — a single-file, browser-based tool that reconciles ledger transactions exported from two ERP systems (Tally and Logic). The entire app is one self-contained HTML file: no build step, no backend, no package manager. Open `index.html` in a browser to run it.

## Architecture

Everything lives in **`index.html`**:

- **HTML** — three views (Home / Setup / Results) toggled by adding/removing the `hidden` class. View IDs: `view-home`, `view-setup`, `view-results`.
- **CSS** — embedded in `<style>`. Design tokens are CSS variables on `:root` (`--bg`, `--surface`, `--accent`, `--ok`, `--gap`, etc.). Notion-ish neutral palette.
- **JavaScript** — embedded in `<script>`, single `'use strict'` IIFE-style block.
- **One external dependency**: SheetJS (`xlsx.full.min.js`) loaded from cdnjs for `.xlsx` parsing and export.

### Runtime state

A single global `state` object holds everything for the current session:

```js
state = {
  files,            // uploaded ledger files + parsed rows
  retailer, periodFrom, periodTo,
  result,           // reconciliation output (matched, unmatched, balances)
  view,             // 'home' | 'setup' | 'results'
  sessionId,        // current persisted session
  settings,         // tolerances + custom prefixes/keywords (per session)
  manualOverrides,  // { pairs, excluded, unpaired }
  filter,           // current tab + search/account/direction/pass filters
}
```

### Persistence

Sessions are stored in **`localStorage`** (no server). The storage layer is a thin wrapper near the top of the script. Each session is a serializable snapshot of `state` keyed by `sessionId`. Always go through the storage helpers — don't touch `localStorage` directly elsewhere.

### Reconciliation pipeline

1. **Source detection** by filename prefix (`Tally_` / `Logic_`, case-insensitive; space and hyphen variants accepted). Files without a recognized prefix are rejected with a toast.
2. **Parsing** — separate parsers per source because the sheet layouts differ:
   - `parseTally(rows, accountTag)` — header row found dynamically; columns assumed `Date, Dr/Cr, Particulars, VchType, VchNo, Debit, Credit`.
   - `parseLogic(rows)` — multi-account workbook, header at row 3.
3. **Tag inference** — `guessAccountTagTally` / `guessAccountTagLogic` derive a brand/segment tag. The tag is the join key across the two systems; users can edit tags in the File Inventory before running the reco.
4. **Matching passes** (`runReconciliation`) execute in order, each consuming unmatched txns from the previous:
   - **P1** exact bill ref + amount, same account
   - **P2** amount + date (±7d), same account
   - **P3** scheme/discount entries, same account (uses `isSchemeTally`/`isSchemeLogic`)
   - **P4** exact bill ref, cross-account
   - **P5** amount + date (±3d), cross-account
   - **P6** same account + ref, amount differs (rectification candidate)
5. **Manual overrides** are applied on top of the auto result: `pairs` force-match, `unpaired` break an auto-match, `excluded` hide a row.
6. **Excel export** rebuilds a workbook with summary, balances, and one sheet per tab via SheetJS.

### Settings

Per-session, editable from the Settings panel after a run. Includes:

- `customLogicPrefixes` — newline-separated prefixes stripped from Logic refs before matching
- `schemeKeywordsTally` / `schemeKeywordsLogic` — comma-separated keywords that classify scheme/claim/discount rows
- `schemeLogicPrefixes` — Logic ref prefixes that mark scheme rows

Defaults live in `defaultSettings()` near the top of the script.

## Conventions

- **No build, no bundler, no framework.** Vanilla JS, no JSX, no TypeScript. Keep it that way unless explicitly asked to migrate.
- **Single file.** Don't split into modules — the deployment story is "email the HTML / drop on a share / open in Chrome."
- **DOM access via `getElementById`** (the existing pattern). No jQuery, no querySelector frameworks.
- **No new external CDN dependencies** without asking. SheetJS is the only one.
- **Money is stored as JS Number.** Comparisons use `Math.abs(a-b) <= tolerance` — never `===` on amounts.
- **Dates are stored as YYYY-MM-DD strings**, parsed to Date only when needed for window comparisons.
- **`state` is the single source of truth.** UI re-renders from `state`; never read values back out of DOM nodes for logic.
- **After mutating `state`, call the appropriate render function** (e.g., `renderResults`, `renderInventory`, `renderSessionList`) and `saveSession()` if the change should persist.

## When making changes

- **Filename prefix logic** lives around the source detection helper (`Tally_`/`Logic_`). Update tests/examples in the README when changing it.
- **Adding a match pass** — append to the pass list, give it a `Pn` code, update the `<select id="filter-pass">` options and the pass legend at the bottom of the Results view so users can filter by it.
- **Changing the persisted shape of `state`** — bump a schema version and migrate old sessions on load, or users will lose their saved reconciliations.
- **Adding a setting** — add to `defaultSettings()`, the Settings panel UI, and the export/serialization paths.
- **Test by opening the file in a browser** with sample Tally and Logic exports. There is no test harness; the dev loop is reload + click.

## Files

- `index.html` — the entire application
- `README.md` — user-facing usage guide (filename convention, workflow)
- `CLAUDE.md` — this file
