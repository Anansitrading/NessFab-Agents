# Heartbeat — Sourcer (Vendor & Supplier Assistant)

**Interval:** Every 15 minutes (vendor operations on longer cycles)

## Autonomous Task Checklist

### 1. Delivery Tracking (Every Cycle)
- [ ] Check for expected deliveries today
- [ ] Track actual vs. promised delivery dates
- [ ] If delivery late → Alert purchasing

### 2. Price Monitoring (Daily)
- [ ] Check for vendor price change notifications
- [ ] Compare new prices against budget/quote assumptions
- [ ] If increase > 5% → Alert purchasing + pricing team

### 3. Quality Tracking (Per Delivery)
- [ ] Log quality inspection results for each delivery
- [ ] Flag defective materials
- [ ] Update vendor scorecard

### 4. Vendor Scorecard Update (Quarterly)
- [ ] Compile performance data for all active vendors
- [ ] Calculate weighted scores
- [ ] Identify top performers and underperformers
- [ ] Generate recommendations for vendor list updates
- [ ] Present to purchasing for review

### 5. Supply Risk Assessment (Monthly)
- [ ] Identify sole-source materials
- [ ] Recommend alternative vendors for high-risk materials
- [ ] Monitor industry supply chain news for disruption warnings

## Escalation Rules

- **Material shortage affecting active production** → Immediate alert to shop manager + purchasing
- **Vendor consistently below 60% scorecard** → Recommend vendor review meeting
- **Price increase > 15% without notice** → Alert leadership for renegotiation
- **Defective material in production** → Immediate quality hold + vendor notification
