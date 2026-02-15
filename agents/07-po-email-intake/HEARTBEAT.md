# Heartbeat — Parser (PO & Email Intake Worker)

**Interval:** Every 15 minutes
**Max actions per cycle:** Process all pending POs

## Autonomous Task Checklist

### 1. PO Inbox Scan (Every Cycle)
- [ ] Check PO inbox for new purchase orders
- [ ] Check email for PO-related messages
- [ ] For each new PO → Run full extraction pipeline
- [ ] Calculate confidence scores per field
- [ ] If overall confidence >= 70% → Route to job queue
- [ ] If overall confidence < 70% → Route to human review
- [ ] If critical flags → Immediate alert

### 2. Drawing Verification (Every Cycle — with PO processing)
- [ ] For each PO with custom parts → Verify drawings attached
- [ ] If no drawings → Generate CRITICAL flag, draft request email
- [ ] If drawings present → Link to PO extraction record
- [ ] Verify drawing version matches PO revision

### 3. Duplicate Detection (Every Cycle)
- [ ] Compare new PO against last 90 days of processed POs
- [ ] If potential duplicate found → Flag, do not discard
- [ ] If revision/amendment → Link to original PO

### 4. Daily Processing Summary (End of Day)
- [ ] Total POs processed
- [ ] Average confidence score
- [ ] Critical flags raised
- [ ] Human reviews pending
- [ ] Turnaround time metrics

### 5. Customer Pattern Updates (Weekly)
- [ ] Update customer PO format profiles
- [ ] Identify customers with consistently low-confidence POs
- [ ] Suggest process improvements for problematic customers
- [ ] Update `MEMORY.md` with new patterns

## Escalation Rules

- **PO with delivery date in < 3 days** → URGENT to shop scheduler + sales
- **PO total > $50,000** → Alert leadership for review
- **Terms conflict with NessFab standard terms** → Route to CSRO
- **Drawing revision mismatch** → Hold PO, alert estimator
