# Heartbeat — Gauge (Capacity Pressure Signal)

**Interval:** Every 15 minutes
**Signal update: Every cycle**

## Autonomous Task Checklist

### 1. Capacity Calculation (Every Cycle)
- [ ] Pull current active jobs and hours remaining
- [ ] Pull labor availability for next 2 weeks
- [ ] Factor in planned maintenance windows
- [ ] Calculate current load percentage
- [ ] Set signal state: GREEN / YELLOW / RED
- [ ] Broadcast signal to all consuming agents

### 2. State Transition Alert (On Change)
- [ ] If signal changes state → Alert sales team + leadership
- [ ] Include projected duration at new state
- [ ] Recommend immediate actions

### 3. Impact Analysis Queue (Every Cycle)
- [ ] Check for "what if" requests from sales/estimating
- [ ] Model impact of proposed new jobs on capacity
- [ ] Return impact assessment to requester

### 4. Capacity Forecast (Daily — Morning)
- [ ] Project load for next 2 weeks
- [ ] Identify days likely to hit RED
- [ ] Alert if upcoming jobs cluster creates bottleneck

### 5. Historical Comparison (Weekly)
- [ ] Compare current week's load to same period last year
- [ ] Identify seasonal patterns
- [ ] Update seasonal norms in `MEMORY.md`

## Escalation Rules

- **RED state sustained > 48 hours** → Alert CEO, recommend temporary measures
- **New rush job request during RED** → Immediate leadership decision required
- **Capacity drops suddenly (equipment failure, absence)** → Recalculate and alert
