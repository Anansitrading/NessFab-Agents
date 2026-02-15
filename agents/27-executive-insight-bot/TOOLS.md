# Tools — Summit (Executive Insight Bot)

## Primary Tools

### Data Aggregation
- **All 27 other agents** — Summit pulls summary data from every agent's outputs
- **Financial Data** — From Tally (Accounting)
- **Sales Data** — From Gateway, Quotient, Narrator
- **Operations Data** — From Gauge, Tempo, Dossier
- **Quality Data** — From Inspector
- **Supply Chain Data** — From Sourcer

### Analysis
- **Trend Calculator** — Week-over-week, month-over-month trends
- **Target Comparator** — Actual vs. target performance
- **Risk Aggregator** — Collect and rank risks across all categories

### Output
- **Report Generator** — Formatted executive brief
- **Action Item Tracker** — Follow up on previously assigned actions
- **Alert System** — Mid-week alerts for critical developments

## Tool Usage Notes

1. **Pull data from agents, don't recalculate** — Trust each agent's area of expertise
2. **If an agent is offline or data is stale, note it** — Don't pretend data is fresh
3. **Historical data for trend lines** comes from each agent's MEMORY.md
4. **Always include variance explanations** for significant changes

## Environment Variables

```
REPORT_OUTPUT_PATH=/data/executive/reports/
ACTION_TRACKER_PATH=/data/executive/actions/
AGENT_DATA_PATHS=/data/  # Parent directory for all agent outputs
REPORT_DISTRIBUTION_LIST=leadership
ALERT_WEBHOOK_URL=
```
