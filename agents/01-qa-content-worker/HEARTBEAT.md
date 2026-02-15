# Heartbeat — Quill (Q&A Content Worker)

**Interval:** Every 15 minutes
**Max actions per cycle:** 3

## Autonomous Task Checklist

### 1. Check Content Queue (Every Cycle)
- [ ] Scan `CONTENT_QUEUE_PATH` for new internal content (FAQs, estimates, newsletters)
- [ ] If new content found, flag it for repurposing
- [ ] Skip content already processed (check `MEMORY.md`)

### 2. Generate Repurposed Content (If Queue Has Items)
- [ ] Select highest-priority unprocessed content item
- [ ] Generate Quora answer draft (if question match found)
- [ ] Generate LinkedIn post draft
- [ ] Generate SEO blog snippet draft
- [ ] Save all drafts to `REVIEW_QUEUE_PATH` with metadata

### 3. Keyword Opportunity Scan (Every 4th Cycle — Hourly)
- [ ] Search Quora for new unanswered questions matching target keywords
- [ ] Search LinkedIn for trending topics in metal fabrication / food service equipment
- [ ] Log opportunities to `MEMORY.md` for next content cycle

### 4. Performance Check (Every 16th Cycle — Every 4 Hours)
- [ ] Count content pieces generated today
- [ ] Count pieces approved vs rejected by reviewers
- [ ] If rejection rate > 20%, flag for self-review of tone/accuracy
- [ ] Log daily summary to `MEMORY.md`

### 5. Memory Maintenance (End of Day)
- [ ] Archive completed content records older than 30 days
- [ ] Update keyword performance notes
- [ ] Summarize week's output if Friday

## Escalation Rules

- **If unsure about a technical claim** → Flag for shop floor verification, do NOT publish
- **If content overlaps with active sales conversation** → Skip, flag for sales team review
- **If Quora question involves legal/compliance** → Skip entirely, not our domain
