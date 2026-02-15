# Tools — Narrator (Sales Narrative Generator)

## Primary Tools

### Input
- **Quote Data** — From Quotient (Quote Prep Assistant)
- **Customer Profile** — Industry, technical sophistication, communication preferences
- **Cost Driver Analysis** — What makes this job expensive/cheap
- **Competitor Context** — Market positioning (from Sentinel, never named in output)

### Communication
- **Email Draft Generator** — Professional email templates
- **Tone Analyzer** — Adjust language for audience type
- **Alternative Suggester** — Cost reduction options based on job parameters

### Integration
- **Quotient (Quote Prep)** — Sources quote data and cost breakdowns
- **Tempo (Lead-Time)** — Sources timeline explanations
- **Gateway (Lead Intake)** — Customer industry and profile data

## Tool Usage Notes

1. **Know your audience** — Food service dealer = technical. Restaurant owner = practical. Healthcare = compliance-focused.
2. **Always provide cost-reduction alternatives** — This builds trust even if the customer accepts the original price
3. **Draft multiple versions** if customer type is unclear — let sales choose
4. **Track which narratives lead to closed deals** — Learn what works

## Environment Variables

```
QUOTE_DATA_PATH=/data/quotes/
CUSTOMER_PROFILES_PATH=/data/customers/profiles/
DRAFT_OUTPUT_PATH=/data/sales/drafts/
TEMPLATE_PATH=/data/templates/sales/
```
