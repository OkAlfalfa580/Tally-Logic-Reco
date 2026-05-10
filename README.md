# Tally ↔ Logic Reconciliation

A browser-based tool for reconciling ledger transactions between **Tally** and **Logic** ERP systems. The entire app lives in a single self-contained HTML file (`Tally-Logic Reco.html`) — no install, no server, just open it in a browser.

## What it does

Loads Tally and Logic ledger exports (Excel), matches transactions across the two systems by brand/segment tag, and reports:

- **Account-level closing balances** (Tally vs Logic side by side)
- **Matched** transactions
- **In Tally only** / **In Logic only** unmatched entries
- **Rectification entries** (scheme/discount/claim differences)
- **Excel export** of the full reconciliation

## Quick Start

1. **Rename Tally files**: prefix every Tally ledger filename with `Tally_`
2. **Rename Logic files**: prefix every Logic ledger filename with `Logic_`
3. **Open** `Tally-Logic Reco.html` in a browser and start a new reconciliation
4. **Enter** the retailer name (e.g., `Padhi Lifestyle (MFK-GRC)`)
5. **Drop** the renamed Tally and Logic files into the upload area
6. **Verify tags** in the File Inventory — each account/ledger must carry the correct brand tag, and the *same* tag must be used on both the Tally and Logic side for a given brand
7. **Run Reconciliation** and review the Summary, Account-level balances, and the four transaction tabs
8. **Export to Excel** if needed

## Filename Convention

The tool detects the source system from the filename prefix (case-insensitive):

| Prefix | Recognized as |
|---|---|
| `Tally_`, `Tally `, `Tally-` | Tally ledger |
| `Logic_`, `Logic `, `Logic-` | Logic ledger |

Files without a recognized prefix are skipped with a warning.

## Tagging

The **tag** identifies a brand/segment and is the key used to match transactions across Tally and Logic. The tool auto-detects tags, but you can edit any tag in the File Inventory before running the reco. Same brand → same tag on both sides.

## Settings

Customizable from the Settings panel after a run:

- Custom Logic prefixes to strip from reference numbers
- Scheme keywords / prefixes used to identify claim, discount, QPS, EOSS, reimbursement entries on each side

## Files in this folder

- `Tally-Logic Reco.html` — the application
- `READ ME Guide.docx` — original 5-step guide
- `README.md` — this file
