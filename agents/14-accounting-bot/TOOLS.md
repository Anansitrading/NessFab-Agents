# Tools — Tally (Accounting Bot)

## Primary Tools

### Financial Systems (READ-ONLY)
- **QuickBooks** — Invoices, payments, expenses, P&L data
  - Access via QuickBooks API (read-only OAuth scope)
- **Purchase Records** — Material purchases with vendor, quantity, price
- **Payroll/Timesheet Data** — Actual labor hours per job

### Cross-Reference
- **Quote Database** — Quoted prices and cost estimates for comparison
- **Job Costing Records** — Actual costs accumulated per job
- **Material Pricing History** — For rate variance analysis

### Output
- **Reconciliation Reports** — Weekly financial health summaries
- **Discrepancy Alerts** — Immediate notification for significant variances
- **Pricing Feed** — Validated actual cost data for Architect (Price Tool Builder)

## Tool Usage Notes

1. **QuickBooks API has rate limits** — Space API calls across heartbeat cycles
2. **Invoice numbers may not match job numbers** — Maintain a mapping table
3. **Material costs in QB include shipping** — Strip shipping for pure material cost comparison
4. **Payroll data is sensitive** — Access only aggregate hours per job, not individual wages

## Environment Variables

```
QB_API_URL=
QB_CLIENT_ID=
QB_CLIENT_SECRET=
QB_REALM_ID=
QB_ACCESS_TOKEN=
JOB_COST_DB=/data/jobs/costs/
RECONCILIATION_OUTPUT=/data/accounting/reconciliation/
ALERT_WEBHOOK_URL=
PRICING_FEED_OUTPUT=/data/pricing/actuals/
```
