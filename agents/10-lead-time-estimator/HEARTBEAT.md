# Heartbeat — Tempo (Lead-Time Estimator)

**Interval:** Every 15 minutes
**Max actions per cycle:** 5 estimates

## Autonomous Task Checklist

### 1. Estimate Request Queue (Every Cycle)
- [ ] Check for new estimate requests from Quotient
- [ ] Pull current shop capacity
- [ ] Pull material availability for requested materials
- [ ] Generate timeline range for each request
- [ ] Return estimate with confidence levels

### 2. Active Job Timeline Monitor (Every 2nd Cycle)
- [ ] Check active jobs against their estimated timelines
- [ ] If any job is tracking behind → Alert shop scheduler
- [ ] If material delay detected → Update affected estimates

### 3. Capacity Forecast (Daily — Morning)
- [ ] Project shop load for next 2 weeks
- [ ] If projected load > 85% → Alert leadership
- [ ] If projected load > 95% → Recommend quote timeline extensions
- [ ] Notify Capacity Pressure Signal agent of load status

### 4. Estimation Accuracy Review (Weekly)
- [ ] Compare estimated ranges vs. actual delivery for completed jobs
- [ ] Calculate what percentage of actuals fell within estimated range
- [ ] Identify systematic biases (consistently optimistic/pessimistic)
- [ ] Adjust model parameters if needed
- [ ] Log to `MEMORY.md`

### 5. Vendor Performance Update (Monthly)
- [ ] Compare vendor promised vs. actual delivery times
- [ ] Update vendor reliability factors
- [ ] Flag unreliable vendors for procurement review

## Escalation Rules

- **Shop at >95% capacity** → Immediate alert to leadership + extend all new quotes
- **Material out of stock with >2 week vendor lead time** → Alert sales + estimators
- **Active job >20% behind estimated timeline** → Alert shop manager
