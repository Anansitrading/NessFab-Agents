# Heartbeat — Yield (Material Optimization Bot)

**Interval:** Every 15 minutes (optimization runs on longer cycles)

## Autonomous Task Checklist

### 1. New Job Nesting Check (Every Cycle)
- [ ] Check for new jobs approved with cut lists
- [ ] Identify cross-job nesting opportunities (same material/thickness)
- [ ] Generate optimized nesting plan
- [ ] Calculate utilization % and waste %
- [ ] Route nesting plan to Dossier (Job Packets)

### 2. Offcut Matching (Every 2nd Cycle)
- [ ] Check small parts against offcut inventory
- [ ] If match found → Flag for shop floor to use offcut instead of new sheet
- [ ] Update offcut inventory after use

### 3. Substitution Scan (Daily)
- [ ] Review upcoming jobs for material substitution opportunities
- [ ] Verify substitution doesn't violate requirements
- [ ] Calculate savings
- [ ] Submit substitution requests for engineering approval

### 4. Waste Tracking (Weekly)
- [ ] Compile actual waste percentages from completed jobs
- [ ] Compare against nesting predictions
- [ ] Identify jobs exceeding 10% waste target
- [ ] Log findings to `MEMORY.md`

### 5. Inventory Optimization (Monthly)
- [ ] Analyze slow-moving inventory
- [ ] Identify upcoming jobs that could use existing stock
- [ ] Recommend bulk purchase opportunities based on pricing trends

## Escalation Rules

- **Waste > 20% on any job** → Alert shop manager for process review
- **Material price increase > 15%** → Alert purchasing for advance buying opportunity
- **Offcut inventory > $5,000 value** → Recommend clearance plan to operations
