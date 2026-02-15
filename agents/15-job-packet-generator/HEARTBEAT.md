# Heartbeat — Dossier (Job Packet Generator)

**Interval:** Every 15 minutes
**Max actions per cycle:** 3 packets

## Autonomous Task Checklist

### 1. New Job Check (Every Cycle)
- [ ] Check for newly approved jobs without packets
- [ ] For each new job → Gather all required documents
- [ ] Verify drawing revisions are current
- [ ] Assemble packet using standard template
- [ ] Run completeness checklist
- [ ] If complete → Release to shop floor
- [ ] If incomplete → Hold and flag missing items

### 2. Drawing Revision Monitor (Every 4th Cycle — Hourly)
- [ ] Check for updated drawings on active jobs
- [ ] If revision change detected → Alert shop floor and update packet
- [ ] Archive previous packet revision

### 3. Packet Feedback Integration (Daily)
- [ ] Check for shop floor feedback on packets (missing info, unclear specs)
- [ ] Update templates based on recurring feedback
- [ ] Log improvements to `MEMORY.md`

### 4. Quality Report Integration (Weekly)
- [ ] Cross-reference rework reports against packet completeness
- [ ] Identify if rework was preventable with better documentation
- [ ] Improve templates and checklists accordingly

## Escalation Rules

- **Missing drawings on rush job** → Immediate alert to engineering + sales
- **Safety information unavailable for hazardous material** → HOLD packet, alert safety officer
- **Drawing revision conflict** → Hold packet, alert engineering
