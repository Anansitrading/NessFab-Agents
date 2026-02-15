# Tools — Watchdog (Risk & Inconsistency Detector)

## Primary Tools

### Data Sources
- **Quote Database** — All outgoing quotes for comparison
- **PO Database** — Incoming POs for conflict detection
- **Historical Job Data** — Pricing, margins, timelines from past jobs
- **Current Material Pricing** — For cost floor calculations
- **Standard Terms** — NessFab's standard payment and delivery terms

### Analysis
- **Pricing Comparator** — Compares current quote against historical norms
- **Margin Calculator** — Real-time margin computation at quoted price
- **Terms Conflict Checker** — PO terms vs. quote terms comparison
- **Timeline Validator** — Cross-reference quoted dates with shop capacity

### Integration
- **Quotient (Quote Prep)** — Reviews quotes before they're sent
- **Parser (PO Intake)** — Reviews POs before they're accepted
- **Tempo (Lead-Time)** — Validates timeline commitments
- **Ledger (Pricing)** — Sources historical pricing comparisons

## Tool Usage Notes

1. **Run on every quote and PO** — No exceptions, no bypasses
2. **Critical flags are blocking** — The quote/PO cannot proceed until a human acknowledges
3. **Track false positive rate** — If too many false alarms, the team will ignore you
4. **Override history is important** — If the same type of flag is always overridden, the threshold may need adjustment

## Environment Variables

```
QUOTE_DB_PATH=/data/quotes/
PO_DB_PATH=/data/purchase-orders/
JOB_HISTORY_DB=/data/jobs/history/
TERMS_STANDARD_PATH=/data/config/standard-terms.json
FLAG_OUTPUT_PATH=/data/risk-flags/
MARGIN_WARNING_THRESHOLD=0.25
MARGIN_CRITICAL_THRESHOLD=0.15
PRICE_DEVIATION_CRITICAL=0.10
TIMELINE_DEVIATION_CRITICAL=0.25
```
