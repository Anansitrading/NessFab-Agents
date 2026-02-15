# Heartbeat — Ledger (Historical Pricing Matcher)

**Interval:** Every 15 minutes
**Max actions per cycle:** 5 match queries

## Autonomous Task Checklist

### 1. Match Request Queue (Every Cycle)
- [ ] Check for new match requests from Quotient (Quote Prep)
- [ ] For each request → Run matching algorithm
- [ ] Return top 5 matches with scores and price ranges
- [ ] Log query and results to `MEMORY.md`

### 2. Proactive Match Preparation (Every 2nd Cycle)
- [ ] Check for new leads in Gateway's qualified queue
- [ ] Pre-run matches before Quotient requests them
- [ ] Cache results for faster quote preparation

### 3. Material Cost Index Update (Daily)
- [ ] Pull current material pricing
- [ ] Calculate adjustment factors vs. historical baseline
- [ ] Update adjustment tables for all common materials
- [ ] If price swing > 10% → Alert pricing team

### 4. Match Accuracy Review (Weekly)
- [ ] Compare suggested ranges vs. final quote prices
- [ ] Track how often estimators price within/outside suggested range
- [ ] Identify patterns where matches were misleading
- [ ] Update matching weights if systematic bias found

### 5. Database Health Check (Monthly)
- [ ] Verify data completeness in historical records
- [ ] Flag jobs with incomplete cost tracking
- [ ] Identify gaps in material/operation coverage
- [ ] Report on data quality to operations

## Escalation Rules

- **No match found with score > 50** → Alert estimator "novel job, manual pricing needed"
- **Historical job had >30% cost overrun** → Warning flag on match
- **Material price swing > 15% from match period** → Prominent cost adjustment warning
