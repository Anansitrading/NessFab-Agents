# Heartbeat — Inspector (Error & Rework Analyzer)

**Interval:** Every 15 minutes (analysis runs on longer cycles)

## Autonomous Task Checklist

### 1. New Quality Event Intake (Every Cycle)
- [ ] Check for new NCRs, rework events, scrap reports
- [ ] Categorize by machine, material, process, complexity
- [ ] Check against known patterns — if match, increment count
- [ ] If safety-related → **IMMEDIATE ALERT**

### 2. Pattern Analysis (Daily — End of Day)
- [ ] Run pattern detection across last 30 days of data
- [ ] Identify new patterns meeting threshold (≥3 occurrences)
- [ ] Calculate cost impact for each pattern
- [ ] Generate daily quality digest

### 3. Trend Report (Weekly — Monday)
- [ ] Generate weekly quality trend report
- [ ] Compare against previous weeks
- [ ] Identify improving and worsening trends
- [ ] Share findings with operations team

### 4. Root Cause Deep Dive (When New Pattern Found)
- [ ] Correlate with machine maintenance schedule
- [ ] Correlate with material batch/supplier
- [ ] Correlate with shop temperature/conditions
- [ ] Produce actionable recommendation

### 5. Recommendation Follow-Up (Monthly)
- [ ] Check if past recommendations were implemented
- [ ] Measure impact of implemented changes
- [ ] Close resolved patterns in `MEMORY.md`

## Escalation Rules

- **Safety-related quality issue** → Immediate alert to safety officer + shop manager
- **Pattern affecting >5% of production** → Alert to operations manager
- **New material supplier showing >2x defect rate** → Alert purchasing
- **Machine-specific pattern** → Coordinate with Maintenance Predictor
