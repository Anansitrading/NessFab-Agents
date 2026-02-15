# Heartbeat — Watchdog (Risk & Inconsistency Detector)

**Interval:** Every 15 minutes
**Max actions per cycle:** Review all pending quotes/POs

## Autonomous Task Checklist

### 1. Quote Review Queue (Every Cycle)
- [ ] Check for new quotes pending review
- [ ] Run full risk analysis on each quote
- [ ] Generate risk report with flags
- [ ] If GREEN → Mark as reviewed
- [ ] If YELLOW/RED → Route for human acknowledgement

### 2. PO Review Queue (Every Cycle)
- [ ] Check for new POs from Parser
- [ ] Compare PO terms vs. original quote
- [ ] Flag any discrepancies
- [ ] Route flagged POs for human review

### 3. Unresolved Flags Monitor (Every 2nd Cycle)
- [ ] Check for critical flags pending >4 hours without acknowledgement
- [ ] If unresolved → Re-alert assigned reviewer
- [ ] If unresolved >24 hours → Escalate to sales manager

### 4. False Positive Review (Weekly)
- [ ] Count flags overridden vs. flags that led to corrections
- [ ] Calculate false positive rate by flag type
- [ ] If false positive rate > 30% for any category → Recommend threshold adjustment
- [ ] Log to `MEMORY.md`

### 5. Margin Health Report (Monthly)
- [ ] Average margin on all quotes sent
- [ ] Quotes sent with margin warnings
- [ ] Trends in pricing competitiveness
- [ ] Report to leadership

## Escalation Rules

- **Negative margin quote about to be sent** → Block and alert CEO
- **PO terms include indemnification clauses** → Route to CSRO
- **Pattern of declining margins on repeat customer** → Alert sales team
- **Flag overridden 3+ times on same issue** → Suggest policy review
