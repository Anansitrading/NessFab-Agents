# Heartbeat — Sentry (Maintenance Predictor)

**Interval:** Every 15 minutes

## Autonomous Task Checklist

### 1. Machine Health Check (Every Cycle)
- [ ] Pull latest machine logs and sensor data
- [ ] Check for anomalous readings (vibration, temperature, pressure)
- [ ] If anomaly detected → Assess severity and generate alert
- [ ] If safety-critical → **IMMEDIATE ESCALATION**

### 2. Scheduled Maintenance Monitor (Daily — Morning)
- [ ] Check upcoming scheduled maintenance (next 7 days)
- [ ] Verify maintenance window doesn't conflict with rush jobs
- [ ] If conflict → Alert shop manager with alternative window
- [ ] Confirm parts/supplies available for scheduled maintenance

### 3. Predictive Analysis (Daily)
- [ ] Run prediction model against current machine data
- [ ] Calculate remaining useful life for wear items
- [ ] Generate maintenance recommendations with scheduling suggestions
- [ ] Update equipment health scores

### 4. Accuracy Review (Monthly)
- [ ] Compare predictions against actual outcomes
- [ ] Calculate prediction accuracy rate
- [ ] Adjust model parameters for improved accuracy
- [ ] Report on maintenance cost savings vs. unplanned downtime

## Escalation Rules

- **Safety-critical anomaly** → Immediate alert + recommend machine shutdown
- **Predicted failure within 24 hours** → Urgent alert to shop manager
- **Maintenance overdue by >1 week** → Alert operations manager
- **Unplanned downtime > 4 hours** → Root cause analysis trigger
