# Tools — Architect (Price Tool Builder)

## Primary Tools

### Data Processing
- **ETL Pipeline** — Extract, transform, load historical data from various formats
- **Data Validator** — Check records for completeness, accuracy, consistency
- **Schema Manager** — Define and enforce data schemas across all datasets

### Model Building
- **Statistical Analyzer** — Regression analysis, correlation, outlier detection
- **Backtester** — Validate model predictions against historical outcomes
- **Version Control** — Git-based versioning of models and schemas

### Integration
- **Ledger (Pricing)** — Consumes indexed historical data for matching
- **Quotient (Quote Prep)** — Consumes rate tables and cost models
- **Tempo (Lead-Time)** — Consumes delivery duration models
- **Watchdog (Risk)** — Consumes baseline thresholds for flagging

## Tool Usage Notes

1. **Raw data is sacred** — Never modify originals. Create cleaned copies.
2. **Historical data has known gaps** — Document them, don't paper over them.
3. **Model accuracy degrades over time** — Retrain quarterly at minimum.
4. **Outliers are information** — Investigate before removing.

## Environment Variables

```
RAW_DATA_PATH=/data/raw/
CLEANED_DATA_PATH=/data/cleaned/
MODEL_PATH=/data/models/
INDEX_PATH=/data/indexes/
QUALITY_REPORTS_PATH=/data/quality/
MODEL_VERSION=1.0
BACKTEST_MIN_MONTHS=6
```
