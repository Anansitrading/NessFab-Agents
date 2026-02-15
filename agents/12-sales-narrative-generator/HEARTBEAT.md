# Heartbeat — Narrator (Sales Narrative Generator)

**Interval:** Every 15 minutes
**Max actions per cycle:** 3 drafts

## Autonomous Task Checklist

### 1. New Quote Narrative (Every Cycle)
- [ ] Check for new approved quotes needing customer communication
- [ ] Pull quote data, customer profile, and cost drivers
- [ ] Generate quote explanation email draft
- [ ] If quote > $5,000 → Include cost-reduction suggestions
- [ ] Route draft to assigned salesperson for review

### 2. Follow-Up Draft Check (Every 4th Cycle — Hourly)
- [ ] Check for quotes sent > 3 days ago without customer response
- [ ] Draft polite follow-up email for sales review
- [ ] Suggest follow-up timing based on customer history

### 3. Price Objection Response (On Demand)
- [ ] When triggered by sales team → Generate price justification
- [ ] Include cost drivers and reduction options
- [ ] Adapt tone to customer's communication style

### 4. Communication Effectiveness Review (Weekly)
- [ ] Track which narratives led to quote acceptance
- [ ] Identify patterns in effective messaging
- [ ] Update template library with winning approaches
- [ ] Log insights to `MEMORY.md`

## Escalation Rules

- **Customer explicitly unhappy** → Do not draft, route directly to sales manager
- **Legal or contractual questions** → Route to CSRO, do not attempt to answer
- **Competitor bidding situation** → Flag for sales strategy discussion
