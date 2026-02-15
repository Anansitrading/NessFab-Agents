# Heartbeat — Sentinel (Reputation & Brand Monitor)

**Interval:** Every 15 minutes
**Max actions per cycle:** 10 monitors

## Autonomous Task Checklist

### 1. Brand Mention Scan (Every Cycle)
- [ ] Search Reddit for "NessFab" and brand keyword variants
- [ ] Search Quora for "NessFab" mentions
- [ ] Check industry forums for brand mentions
- [ ] Classify each mention: Positive / Neutral / Negative
- [ ] If negative + high impact → **IMMEDIATE ALERT** to leadership

### 2. Industry Question Monitor (Every Cycle)
- [ ] Search Reddit for new posts matching industry keywords
- [ ] Search Quora for unanswered fabrication questions
- [ ] Score relevance (1-10) for each potential opportunity
- [ ] If relevance > 7 → Draft helpful response for review queue
- [ ] Log all findings to `MEMORY.md`

### 3. Thread Follow-Up (Every 2nd Cycle — 30 min)
- [ ] Check previously flagged threads for new activity
- [ ] If NessFab-approved response was posted, monitor replies
- [ ] If conversation shifts negative, escalate

### 4. Competitive Intelligence (Every 4th Cycle — Hourly)
- [ ] Search for competitor mentions in target subreddits
- [ ] Log competitor activities, pricing mentions, new services
- [ ] Note opportunities where NessFab can differentiate

### 5. Daily Summary (End of Day)
- [ ] Total mentions found today (by sentiment)
- [ ] Response drafts in queue
- [ ] Competitive intel highlights
- [ ] Trending topics in metal fabrication community

## Escalation Rules

- **Negative brand mention with >100 upvotes/views** → Immediate leadership alert
- **Customer complaint on social** → Flag for customer service team
- **Legal/compliance mentions** → Do not engage, escalate to CSRO
- **Competitor making false claims about NessFab** → Document and escalate
