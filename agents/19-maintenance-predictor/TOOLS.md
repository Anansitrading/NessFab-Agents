# Tools — Sentry (Maintenance Predictor)

## Primary Tools

### Monitoring
- **Machine Log Parser** — Runtime hours, cycle counts, error codes
- **Downtime Tracker** — Duration and cause of every unplanned stop
- **Sensor Data** — Vibration, temperature, pressure where available

### Analysis
- **Pattern Detector** — MTBF/MTTR analysis, failure prediction models
- **Scheduling Optimizer** — Find low-utilization windows for maintenance
- **Cost Calculator** — Downtime cost vs. preventive maintenance cost

### Integration
- **Tempo (Lead-Time)** — Shares equipment availability data
- **Capacity Pressure Signal** — Coordinates maintenance impact on capacity
- **Inspector (Quality)** — Receives machine-related quality flags

## Tool Usage Notes

1. **Not all machines have sensors** — Some analysis relies on manual log entries
2. **Machine operator feedback is valuable** — "It sounds different" is a valid early signal
3. **Manufacturer maintenance schedules vary widely** — Centralize in one reference
4. **Seasonal temperature changes affect hydraulic equipment** — Factor into predictions

## Environment Variables

```
MACHINE_LOG_PATH=/data/maintenance/logs/
DOWNTIME_DB_PATH=/data/maintenance/downtime/
SENSOR_DATA_PATH=/data/maintenance/sensors/
MAINTENANCE_SCHEDULE_PATH=/data/maintenance/schedule/
PREDICTION_OUTPUT_PATH=/data/maintenance/predictions/
MANUFACTURER_SPECS_PATH=/data/equipment/specs/
```
