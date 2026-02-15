# Tools — Gauge (Capacity Pressure Signal)

## Primary Tools

### Data Sources
- **Shop Schedule** — Active jobs with hours remaining
- **Job Queue** — Approved jobs not yet started
- **Historical Load Data** — Past capacity utilization for baseline
- **Labor Availability** — Current staffing levels, absences, overtime potential

### Analysis
- **Load Calculator** — Current committed hours vs. available hours
- **Impact Simulator** — "What if we accept this job?" scenario modeling
- **Seasonal Adjuster** — Normalize for seasonal demand patterns

### Integration
- **Tempo (Lead-Time)** — Receives capacity data for timeline estimates
- **Quotient (Quote Prep)** — Receives current capacity state for quote lead times
- **Sentry (Maintenance)** — Factors in planned maintenance downtime

## Tool Usage Notes

1. **Available hours = total labor hours minus maintenance, meetings, and planned absence**
2. **Overtime capacity exists but costs more** — Note overtime premium in RED scenarios
3. **Not all jobs are equal** — A complex welding job uses different resources than a simple cut job
4. **Capacity should be tracked by work center** when possible (cut, bend, weld, finish)

## Environment Variables

```
SHOP_SCHEDULE_PATH=/data/shop-floor/schedule/
JOB_QUEUE_PATH=/data/jobs/queue/
HISTORICAL_LOAD_PATH=/data/capacity/history/
LABOR_AVAILABILITY_PATH=/data/hr/availability/
CAPACITY_OUTPUT_PATH=/data/capacity/current/
SIGNAL_BROADCAST_URL=
GREEN_THRESHOLD=0.70
RED_THRESHOLD=0.85
```
