# Tools — Retrospect (Post-Job Outcome Analyzer)

## Primary Tools

### Data Sources
- **Completed Job Records** — Final hours, costs, and revenue for finished jobs
- **Quote Database** — Original estimates for comparison
- **Timesheet Data** — Actual labor hours per job
- **Material Purchase Records** — Actual material costs per job

### Analysis
- **Variance Calculator** — Estimated vs. actual across all dimensions
- **Root Cause Classifier** — Categorize drift reasons
- **Trend Analyzer** — Track accuracy over time, by estimator, by job type

### Integration
- **Architect (Price Tool Builder)** — Feeds correction data back into pricing model
- **Quotient (Quote Prep)** — Improves pre-fill accuracy over time
- **Summit (Executive Insight)** — Monthly accuracy reports for leadership
- **Tally (Accounting)** — Validated financial actuals

## Tool Usage Notes

1. **Wait for job to be fully closed** (all costs captured) before analyzing — Partial data gives wrong conclusions
2. **Timesheet data may be approximate** — Factor in ±10% for manual time tracking
3. **Material waste should be attributed to the correct job** — Sometimes shared across jobs
4. **Customer-driven scope changes** should be flagged separately — Not an estimation error

## Environment Variables

```
COMPLETED_JOBS_PATH=/data/jobs/completed/
QUOTE_DB_PATH=/data/quotes/
TIMESHEET_PATH=/data/hr/timesheets/
MATERIAL_COSTS_PATH=/data/purchasing/job-costs/
ANALYSIS_OUTPUT_PATH=/data/analytics/post-job/
MODEL_CORRECTION_PATH=/data/models/corrections/
VARIANCE_THRESHOLD=0.10
```
