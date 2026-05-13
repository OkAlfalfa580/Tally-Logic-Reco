# GRC Garments — Tally vs Logic Reconciliation Tool

A single-file HTML application for reconciling Tally (accounting) and Logic (retail billing) ledgers across all brands managed by GRC Garments Pvt. Ltd.

## How to use

1. Open `index.html` in any modern browser (Chrome recommended)
2. Click **+ New Reconciliation**
3. Name the retailer and set the period
4. Drag and drop ledger files — filenames must start with `Tally_` or `Logic_`
5. Verify account tags in the File Inventory, then click **Run Reconciliation**
6. Review results across the 4 tabs (Matched, In Tally Only, In Logic Only, Rectification Entries)
7. Export to Excel using the **⬇ Export Excel** button

## File naming convention

| System | Format | Example |
|--------|--------|---------|
| Tally | `Tally_<RetailerName>_<Brand>.xlsx` or `.xls` | `Tally_MODI_COLLECTION_-_BH_-_ANGUL.xlsx` |
| Logic | `Logic_<RetailerName>.xlsx` | `Logic_MODI_COLLECTION_-_ANGUL.xlsx` |

## Supported brands

| Tag | Brand | Voucher Prefixes |
|-----|-------|-----------------|
| BH | BIBA Home / Being Human | BH-, SRBH- |
| RR | Rare Rabbit | RRB-, SRRR- |
| LEVIS | Levi's | GLVS- |
| WC | W (womenswear) | WC-, WSR- |
| MEGHA | NCL / Megha brand | NCL-, SNCL- |
| KKCL | Kewal Kiran (Mufti/Killer) | KGMF-, KSPG-, KOTH- |
| TWILLS | Twills | TW-, TWSR-, GFOT-, TLS- |
| BLACKBERRYS | Blackberrys | BL-, BLSR-, SPBL- |
| ZOLA | Zola | ZO-, ZOSR- |
| SWEETDREAMS | Sweet Dreams | SD-, SDSR- |
| BIBA | BIBA (standalone) | BB-, BBSR- |
| DEAL | Deal | DL-, DLSR- |
| MONTECARLO | Monte Carlo | MC-, MCSR- |

## Matching engine — 6 passes

| Pass | Logic |
|------|-------|
| P1 | Same account, exact bill reference + amount (±₹2) |
| P2 | Same account, amount (±₹1) + date (±7 days) |
| P3 | Same account, scheme/discount entries (±₹500, ±60 days) |
| P4 | Cross-account, exact bill reference + amount |
| P5 | Cross-account, amount (±₹1) + date (±3 days) |
| P6 | Same account & reference, amount differs |
| M | Manual pair (user-set) |

## Features

- **History** — all reconciliations saved in browser localStorage, reopenable anytime
- **Manual override** — pair, unpair, or exclude individual entries with audit reason
- **Settings** — adjust all matching tolerances per session; re-match without re-uploading
- **Excel export** — 5-sheet report (Summary, Rectification Entries, Matched, Tally Only, Logic Only)
- **Rectification entries** — auto-generated two-option suggestions for every unmatched item

## Sessions

Sessions persist in browser localStorage. Export to Excel regularly as your permanent record. Sessions are browser/machine specific and do not sync across devices.

## Version history

| Version | Changes |
|---------|---------|
| v1 | Core engine + UI |
| v2 | History + session persistence |
| v3 | Manual override + settings + Excel export |
| v4 | Logic column layout variant fix; Twills brand; .xls support |
| v5 | Blackberrys, Zola, Sweet Dreams, BIBA, Deal, Monte Carlo brands added |
