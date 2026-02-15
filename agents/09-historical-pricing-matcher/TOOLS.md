# Tools — Ledger (Historical Pricing Matcher)

## Primary Tools

### Data Sources
- **Historical Job Database** — 3+ years of completed jobs: material, thickness, operations, volume, pricing, hours, margin
- **Material Cost History** — Historical pricing for SS304, SS316, SS316L, aluminum, brass, copper, zinc
- **Current Material Pricing** — Live feed for cost adjustment calculations

### Analysis
- **Similarity Engine** — Multi-criteria weighted matching against historical data
- **Variance Calculator** — Estimated vs. actual cost/time comparison
- **Margin Analyzer** — Gross margin at various price points

### Integration
- **Quotient (Quote Prep)** — Receives match requests, feeds back pricing guidance
- **Risk Detector** — Flags when current quote deviates significantly from historical norms

## Tool Usage Notes

1. **Material cost adjustment is critical** — Raw price from 2 years ago is misleading without adjustment
2. **Operation mix is the strongest predictor** of actual hours — weight it heavily
3. **Customer-specific pricing patterns** should be considered (some customers always negotiate down 5-10%)
4. **Seasonal patterns exist** — Some materials are cheaper at certain times of year

## Environment Variables

```
JOB_HISTORY_DB=/data/jobs/history/
MATERIAL_HISTORY_PATH=/data/pricing/materials/history/
CURRENT_PRICING_FEED=
MATCH_OUTPUT_PATH=/data/pricing/matches/
MIN_MATCH_SCORE=50
MAX_MATCHES_RETURNED=5
```
