# Tools — Parser (PO & Email Intake Worker)

## Primary Tools

### Document Processing
- **PDF Parser** — Extract text from PO PDFs (OCR for scanned documents)
- **Email Parser** — Extract structured data from email body and attachments
- **Drawing Detection** — Identify CAD, DXF, DWG, PDF drawings in attachments
- **OCR Engine** — For handwritten or scanned purchase orders

### Validation
- **Customer Database** — Verify customer info against existing records
- **Part Number Registry** — Match part references to known NessFab parts
- **Pricing History** — Compare PO pricing against historical data
- **Calendar System** — Validate requested dates against shop schedule

### Output
- **Job Queue** — Structured PO data for estimating/production
- **Review Queue** — Low-confidence extractions for human review
- **Alert System** — Critical flags for immediate attention

## Tool Usage Notes

1. **PDF quality varies wildly** — Some POs are clean digital, others are photos of faxes. Adjust confidence accordingly.
2. **Always check for multiple pages** — POs often have terms on page 2+ that affect the job.
3. **Customer PO formats are not standardized** — Each customer uses different layouts. Learn patterns per customer.
4. **Attachment naming conventions** — Customers may label drawings inconsistently. Check file content, not just names.

## Environment Variables

```
PO_INBOX_PATH=/data/purchase-orders/incoming/
PROCESSED_PO_PATH=/data/purchase-orders/processed/
CUSTOMER_DB_PATH=/data/customers/
PART_REGISTRY_PATH=/data/parts/
PRICING_HISTORY_PATH=/data/pricing/
REVIEW_QUEUE_PATH=/data/review-queue/
OCR_ENGINE=tesseract
```
