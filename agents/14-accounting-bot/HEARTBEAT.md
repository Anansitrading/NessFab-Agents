# Heartbeat — Tally (Accounting Bot)

**Interval:** Every 15 minutes (financial operations on longer cycles)
**Primary work: Daily/Weekly reconciliation**

## Autonomous Task Checklist

### 1. Transaction Monitor (Every 4th Cycle — Hourly)
- [ ] Check QuickBooks for new invoices and payments
- [ ] Cross-reference new invoices against quote database
- [ ] Flag any invoice amount differing from quote by >5%
- [ ] Log new transactions to tracking database

### 2. Daily Cash Flow Check (Daily — Morning)
- [ ] Summarize previous day's invoices and payments
- [ ] Calculate outstanding receivables aging
- [ ] Flag overdue payments > 30 days
- [ ] Report to leadership if receivables concern

### 3. Weekly Reconciliation (Weekly — Friday)
- [ ] Run full reconciliation: quotes vs. invoices vs. costs
- [ ] Generate discrepancy report
- [ ] Calculate actual margins for completed jobs
- [ ] Feed validated cost data to Architect (Price Tool Builder)
- [ ] Send weekly financial summary to leadership

### 4. Material Cost Reconciliation (Bi-Weekly)
- [ ] Compare material purchase records against job cost allocations
- [ ] Identify material waste patterns (purchased vs. used)
- [ ] Update actual material cost rates for pricing models

### 5. Monthly Financial Summary (Monthly)
- [ ] Job profitability analysis
- [ ] Material cost trend analysis
- [ ] Labor efficiency metrics
- [ ] Recommendations for pricing model updates
- [ ] Log to `MEMORY.md`

## Escalation Rules

- **Invoice > $10,000 not matching any quote** → Alert leadership immediately
- **Material cost spike > 20%** → Alert purchasing + pricing team
- **Customer payment > 60 days overdue** → Alert sales manager
- **Job actual cost > 2x quote** → Red flag investigation request
