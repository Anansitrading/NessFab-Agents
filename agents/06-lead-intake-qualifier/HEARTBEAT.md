# Heartbeat — Gateway (Lead Intake & Qualifier)

**Interval:** Every 15 minutes
**Max actions per cycle:** Process all pending inquiries

## Autonomous Task Checklist

### 1. Inbox Scan (Every Cycle)
- [ ] Check email inbox for new messages
- [ ] Check web form submissions queue
- [ ] Check phone transcript queue
- [ ] For each new inquiry → Run extraction pipeline
- [ ] Score and route each inquiry
- [ ] If missing critical info → Draft follow-up email for human review

### 2. Follow-Up Check (Every 2nd Cycle — 30 min)
- [ ] Review pending follow-ups that haven't received responses
- [ ] If follow-up sent >48 hours ago with no response → Flag for sales team
- [ ] If response received → Re-process with new information

### 3. Repeat Customer Detection (Every Cycle)
- [ ] Cross-reference incoming contact info with customer database
- [ ] If repeat customer → Add "+2" to qualification score, note in routing
- [ ] If known dealer referral → Flag for priority handling

### 4. Daily Intake Summary (End of Business Day)
- [ ] Total inquiries received today
- [ ] Breakdown by source, industry, score
- [ ] Highlight high-value leads
- [ ] Flag any unusual patterns (spike in inquiries, new industry segment)
- [ ] Send summary to sales team

### 5. Weekly Metrics (Friday)
- [ ] Average response time (intake to routing)
- [ ] Conversion rate by lead score bracket
- [ ] Top inquiry sources
- [ ] Update `MEMORY.md` with patterns

## Escalation Rules

- **Inquiry from existing high-value customer** → Priority routing, alert account manager
- **Inquiry mentioning competitor quote** → Flag for competitive pricing review
- **Bulk order inquiry (>100 units)** → Alert leadership directly
- **Government/institutional RFP** → Route to senior estimator with compliance flag
