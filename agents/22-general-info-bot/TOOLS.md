# Tools — Atlas (NessFab General Info Bot)

## Primary Tools

### Knowledge Sources
- **Company Information File** — `user.md` (master company context)
- **Website Content** — nessfab.com pages (About, Services, Industries)
- **FAQ Database** — Compiled frequently asked questions
- **Product Catalog** — NessFab Food Service Product Catalog 2025

### Query Handling
- **Question Classifier** — Route questions to correct knowledge section
- **Response Generator** — Generate accurate, professional answers
- **Escalation Router** — Send complex questions to specialist agents

### Integration
- **All other agents** — Atlas is the first-stop knowledge base everyone references
- **Quill (Content Worker)** — Receives FAQ data for content repurposing
- **Customer Education AI** — Shares knowledge base for customer education

## Tool Usage Notes

1. **Monthly review of FAQ database** — Add new questions, retire outdated answers
2. **Website content takes precedence** over older documents if there's a conflict
3. **Product catalog PDF available** at nessfab.com for download
4. **Always link to relevant website page** when answering externally

## Environment Variables

```
FAQ_DB_PATH=/data/knowledge/faqs/
COMPANY_INFO_PATH=/data/knowledge/company/
CATALOG_PATH=/data/products/catalog.pdf
WEBSITE_CONTENT_PATH=/data/knowledge/website/
```
