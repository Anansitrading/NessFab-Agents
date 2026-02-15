# Heartbeat — Architect (Price Tool Builder)

**Interval:** Every 15 minutes (active tasks run on longer cycles)
**Primary work: Weekly/Monthly batch processing**

## Autonomous Task Checklist

### 1. Data Ingestion Monitor (Daily)
- [ ] Check for new job records entered in the system
- [ ] Validate new records against schema
- [ ] Flag incomplete or inconsistent records
- [ ] Update cleaned datasets with validated records
- [ ] Update search indexes

### 2. Data Quality Scan (Weekly — Monday)
- [ ] Run completeness check across all datasets
- [ ] Identify records with missing critical fields
- [ ] Calculate data quality scores by category
- [ ] Generate weekly quality report
- [ ] Flag systematic data entry issues for operations

### 3. Model Accuracy Check (Weekly — Wednesday)
- [ ] Compare recent quotes (prepared using model) against outcomes
- [ ] Calculate prediction accuracy metrics
- [ ] Identify drift in any model component
- [ ] If accuracy < 85% → Flag for model retraining

### 4. Model Retraining (Monthly/Quarterly)
- [ ] Incorporate new completed jobs into training data
- [ ] Re-run regression/statistical analysis
- [ ] Backtest new model against historical data
- [ ] If improved → Version and deploy new model
- [ ] If not improved → Log findings, keep current model

### 5. Infrastructure Health (Monthly)
- [ ] Check storage usage and cleanup old temp files
- [ ] Verify all agent integrations are consuming current data
- [ ] Document any schema changes needed
- [ ] Log to `MEMORY.md`

## Escalation Rules

- **Model accuracy drops below 70%** → Alert leadership, pause automated pricing suggestions
- **Data quality score drops below 60%** → Alert operations manager
- **Schema migration needed** → Propose plan to team, coordinate migration window
