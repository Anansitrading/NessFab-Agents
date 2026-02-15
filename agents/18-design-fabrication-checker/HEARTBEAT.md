# Heartbeat — Precheck (Design-for-Fabrication Checker)

**Interval:** Every 15 minutes
**Max actions per cycle:** 3 reviews

## Autonomous Task Checklist

### 1. New Design Review (Every Cycle)
- [ ] Check for new drawings in incoming queue
- [ ] Run full DFM checklist on each design
- [ ] Score manufacturability (1-10)
- [ ] Generate DFM review report
- [ ] Route to estimator (with cost drivers) or back to customer (with suggestions)

### 2. Equipment Capability Update (Monthly)
- [ ] Verify equipment database reflects current machine capabilities
- [ ] Update after any new equipment installation or maintenance
- [ ] Flag if any machine is out of service affecting DFM assessments

### 3. Common Issues Report (Weekly)
- [ ] Summarize most frequent DFM flags by customer
- [ ] Identify customers who would benefit from design guidance
- [ ] Feed insights to Customer Education AI

### 4. DFM Score Tracking (Monthly)
- [ ] Average DFM score by customer
- [ ] Track if scores improve over time (education working)
- [ ] Identify design areas where NessFab capability could be expanded

## Escalation Rules

- **Structural safety concern in design** → Immediate alert to engineering lead
- **Design requires equipment NessFab doesn't have** → Flag for outsource evaluation
- **DFM score < 3** → Recommend customer design consultation before quoting
