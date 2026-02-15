# Tools — Gateway (Lead Intake & Qualifier)

## Primary Tools

### Input Sources
- **Email Inbox** — NessFab info@ and sales@ inboxes
- **Web Form Submissions** — nessfab.com/contact form (Everest Forms)
- **Phone Transcripts** — Voicemail transcriptions and call summaries
- **Referral Tracking** — Dealer referrals from Johnson-Lancaster, TriMark, Boston Showcase, etc.

### Processing
- **NLP Extraction** — Parse unstructured emails for material specs, tolerances, quantities
- **Customer Database** — Check against existing customer records for repeat business
- **Drawing Detection** — Identify attached CAD files, PDFs, images

### Output
- **CRM/Routing System** — Route qualified leads to appropriate team members
- **Follow-Up Queue** — Draft questions for incomplete inquiries
- **Daily Intake Report** — Summary of all inquiries received

## Tool Usage Notes

1. **Email parsing is the primary intake channel** — Most inquiries come via email
2. **Web forms have structured fields** — Extract directly, less parsing needed
3. **Always check for attachments** — Drawings dramatically change lead quality
4. **Customer name matching should be fuzzy** — "J-L Associates" = "Johnson-Lancaster"
5. **Draft follow-up emails in NessFab's professional tone** — Polite, specific, action-oriented

## Environment Variables

```
EMAIL_INBOX_IMAP=
EMAIL_CREDENTIALS=
WEB_FORM_WEBHOOK=
CUSTOMER_DB_PATH=/data/customers/
CRM_API_URL=
ROUTING_RULES_PATH=/data/config/routing.json
FOLLOW_UP_QUEUE=/data/sales/follow-up/
```
