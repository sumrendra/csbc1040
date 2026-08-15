# Global masters research (Indian BBA profile)

Verified CSV datasets and guides for **~12-month business master’s** programmes with **post-study work pathways**, targeting tuition around **CAD $30k** (with tiered flex for Tier A countries).

## Quick links

| Resource | Description |
|----------|-------------|
| [`research/README.md`](research/README.md) | Full CSV index (9 countries) |
| [`global-masters-research-PLAN.md`](global-masters-research-PLAN.md) | Execution plan & status |
| [`global-masters-shortlist-business-under-budget.csv`](global-masters-shortlist-business-under-budget.csv) | Cross-country business shortlist (403 programmes) |
| [`india-bba-top30-one-year-masters.csv`](india-bba-top30-one-year-masters.csv) | Curated India BBA top-30 |
| [`research/countries/germany/commerce-masters-application-guide.md`](research/countries/germany/commerce-masters-application-guide.md) | Germany BCom/BBA application guide |

## Scripts

```bash
python3 scripts/merge_drafts_to_csv.py      # rebuild country CSVs from draft JSON
python3 scripts/build_global_shortlist.py   # rebuild business shortlist
python3 scripts/validate_csv.py *-under-budget.csv global-masters-shortlist-business-under-budget.csv
```

**Note:** `canada-1yr-masters-pgwp-under-30k-cad.csv` uses a legacy column layout; use `canada-masters-pgwp-under-budget.csv` for validation.
