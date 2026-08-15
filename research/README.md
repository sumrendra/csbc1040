# Global masters CSV index

Indian BBA profile · ~12-month master’s where available · post-study work · tuition ≈ CAD $30k (see `research/FX-RATES.md`).

| Country | File | Rows | Last verified |
|---------|------|------|---------------|
| Canada | [`canada-1yr-masters-pgwp-under-30k-cad.csv`](../canada-1yr-masters-pgwp-under-30k-cad.csv) | 83 | 2026-07-23 (legacy columns) |
| Canada (unified) | [`canada-masters-pgwp-under-budget.csv`](../canada-masters-pgwp-under-budget.csv) | 83 | 2026-07-23 |
| Ireland | [`ireland-1yr-masters-stamp1g-under-budget.csv`](../ireland-1yr-masters-stamp1g-under-budget.csv) | 48 | 2026-07-23 |
| United Kingdom | [`uk-1yr-masters-graduate-route-under-budget.csv`](../uk-1yr-masters-graduate-route-under-budget.csv) | 81 | 2026-07-23 |
| Germany | [`germany-masters-jobseeker-under-budget.csv`](../germany-masters-jobseeker-under-budget.csv) | 23 | 2026-07-23 (BCom/BBA filtered) |
| France | [`france-masters-aps-under-budget.csv`](../france-masters-aps-under-budget.csv) | 53 | 2026-07-23 |
| Portugal | [`portugal-masters-art122-under-budget.csv`](../portugal-masters-art122-under-budget.csv) | 45 | 2026-07-23 |
| Poland | [`poland-masters-graduate-permit-under-budget.csv`](../poland-masters-graduate-permit-under-budget.csv) | 44 | 2026-07-23 |
| Italy | [`italy-masters-jobseeker-under-budget.csv`](../italy-masters-jobseeker-under-budget.csv) | 47 | 2026-07-23 |
| New Zealand | [`newzealand-masters-pswv-under-budget.csv`](../newzealand-masters-pswv-under-budget.csv) | 50 | 2026-07-23 |

**Regenerate:** `python3 scripts/merge_drafts_to_csv.py`  
**Validate:** `python3 scripts/validate_csv.py *-under-budget.csv global-masters-shortlist-business-under-budget.csv`  
(Legacy `canada-1yr-masters-pgwp-under-30k-cad.csv` uses older columns — validate `canada-masters-pgwp-under-budget.csv` instead.)

**Shortlist (business, under budget):** [`global-masters-shortlist-business-under-budget.csv`](../global-masters-shortlist-business-under-budget.csv)

**Germany (commerce):** [`commerce-masters-application-guide.md`](countries/germany/commerce-masters-application-guide.md) · [`commerce-bba-filter-methodology.md`](countries/germany/commerce-bba-filter-methodology.md)

Raw research: `research/countries/<country>/raw-findings.md` + `draft-programs.json`.