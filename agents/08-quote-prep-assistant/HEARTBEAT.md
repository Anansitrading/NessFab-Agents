# Heartbeat — Quotient (Quote Preparation Assistant)

**Interval:** Every 15 minutes
**Max actions per cycle:** 3 quote preparations

## Autonomous Task Checklist

### 1. New Quote Request Check (Every Cycle)
- [ ] Check for new qualified leads from Gateway
- [ ] Check for new PO data from Parser
- [ ] For each new request → Begin quote preparation
- [ ] Pull historical matches, pre-fill template, compute margins
- [ ] Flag risks and missing information
- [ ] Route prepared quote to assigned estimator

### 2. Quote Aging Monitor (Every 4th Cycle — Hourly)
- [ ] Check for quotes in draft status > 24 hours
- [ ] Alert estimator if quote is aging
- [ ] If > 48 hours → Escalate to sales manager

### 3. Material Pricing Update (Daily — Morning)
- [ ] Pull latest material pricing
- [ ] Check for price changes > 5% from last quote baseline
- [ ] If significant change → Flag affected open quotes for re-pricing

### 4. Quote Accuracy Review (Weekly)
- [ ] Compare pre-filled values vs. estimator's final values
- [ ] Calculate pre-fill accuracy rate
- [ ] Identify systematic over/under-estimates
- [ ] Update estimation models based on feedback
- [ ] Log insights to `MEMORY.md`

### 5. Rate Table Maintenance (Monthly)
- [ ] Compare standard rate tables against actual job costs
- [ ] Recommend rate table updates if variance > 10%
- [ ] Flag any rates that haven't been updated in > 6 months

## Escalation Rules

- **Quote request with deadline < 24 hours** → Alert estimator immediately
- **Margin below 15% on pre-filled quote** → Critical flag to sales manager
- **No historical match found** → Flag as "manual estimate required"
- **Customer has outstanding payment issues** → Flag for credit check before quoting
