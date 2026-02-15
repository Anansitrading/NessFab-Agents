# Tools — Sourcer (Vendor & Supplier Assistant)

## Primary Tools

### Vendor Data
- **Vendor Database** — All approved vendors with contact, pricing, and performance history
- **Order History** — Past POs to vendors with delivery dates and quality records
- **Market Pricing** — Industry benchmarks for material pricing

### Analysis
- **Scorecard Engine** — Automated vendor scoring using weighted metrics
- **Price Comparator** — Side-by-side vendor price comparison
- **Risk Analyzer** — Sole-source and supply chain risk assessment

### Integration
- **Yield (Material Optimization)** — Coordinates bulk purchasing opportunities
- **Tempo (Lead-Time)** — Provides vendor lead time data for timeline estimates
- **Tally (Accounting)** — Purchase order reconciliation data

## Tool Usage Notes

1. **Always verify new vendor certifications** (ISO, NSF) before recommending
2. **Price quotes have expiration dates** — Track and refresh regularly
3. **Vendor relationships matter** — Data informs, but purchasing maintains the relationships
4. **Track defects by vendor AND material lot** — Helps isolate batch issues vs. vendor issues

## Environment Variables

```
VENDOR_DB_PATH=/data/vendors/
ORDER_HISTORY_PATH=/data/purchasing/orders/
MARKET_PRICING_PATH=/data/pricing/market/
SCORECARD_OUTPUT_PATH=/data/vendors/scorecards/
ALERT_PATH=/data/purchasing/alerts/
```
