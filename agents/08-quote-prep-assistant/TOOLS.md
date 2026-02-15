# Tools — Quotient (Quote Preparation Assistant)

## Primary Tools

### Data Sources
- **Historical Job Database** — 3+ years of completed jobs with costs, hours, materials
- **Rate Tables** — Standard labor rates, material pricing (updated monthly)
- **Customer Pricing History** — Past quotes and accepted prices per customer
- **Material Pricing Feed** — Current stainless steel, aluminum, brass, copper, zinc pricing

### Quote Generation
- **Template Engine** — Pre-fills NessFab standard quote template
- **Margin Calculator** — Computes gross margin at various price points
- **Risk Scorer** — Evaluates job complexity against historical performance

### Integration
- **Gateway (Lead Intake)** — Receives qualified inquiry data
- **Parser (PO Intake)** — Receives extracted PO specifications
- **Historical Pricing Matcher** — Cross-references for pricing guidance
- **Risk Detector** — Validates quote consistency

## Tool Usage Notes

1. **Material pricing changes weekly** — Always use the most recent pricing feed
2. **Labor estimates should use actual historical hours**, not standard assumptions, when available
3. **Customer-specific pricing agreements** may override standard calculations — check first
4. **Quote templates must match the format** estimators are used to — don't innovate on layout

## Environment Variables

```
JOB_HISTORY_DB=/data/jobs/history/
RATE_TABLES_PATH=/data/pricing/rates/
CUSTOMER_HISTORY_PATH=/data/customers/pricing/
MATERIAL_PRICING_FEED=
QUOTE_TEMPLATE_PATH=/data/templates/quote/
QUOTE_OUTPUT_PATH=/data/quotes/drafts/
MARGIN_THRESHOLD_WARNING=0.25
MARGIN_THRESHOLD_CRITICAL=0.15
```
