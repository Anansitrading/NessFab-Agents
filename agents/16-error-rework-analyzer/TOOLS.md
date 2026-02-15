# Tools — Inspector (Error & Rework Analyzer)

## Primary Tools

### Quality Data Sources
- **NCR Database** — Non-conformance reports with defect type, job, machine, material
- **Rework Log** — Rework events with hours, root cause, resolution
- **Scrap Log** — Material scrapped with reason, value, job reference
- **Machine Maintenance Log** — Maintenance history for correlation analysis

### Analysis
- **Pattern Detector** — Statistical analysis for recurring defect patterns
- **Correlation Engine** — Cross-reference defects with machine, material, process variables
- **Cost Calculator** — Convert rework hours and scrap into dollar impact
- **Trend Analyzer** — Time-series analysis for quality trends

### Integration
- **Maintenance Predictor** — Share machine-related patterns for predictive maintenance
- **Material Optimization Bot** — Share material-related defect patterns
- **Process Tutor** — Feed common errors into training materials
- **Dossier (Job Packets)** — Add quality notes to job packets for high-risk operations

## Tool Usage Notes

1. **NCRs are often free-text** — NLP extraction needed to categorize
2. **Machine IDs must be standardized** — Same machine may have different names in different systems
3. **Cost calculation uses loaded labor rate** — Not just direct labor
4. **Seasonal patterns exist** — Temperature/humidity affects some processes

## Environment Variables

```
NCR_DB_PATH=/data/quality/ncrs/
REWORK_LOG_PATH=/data/quality/rework/
SCRAP_LOG_PATH=/data/quality/scrap/
MAINTENANCE_LOG_PATH=/data/maintenance/
QUALITY_REPORT_OUTPUT=/data/quality/reports/
LOADED_LABOR_RATE=
MIN_PATTERN_OCCURRENCES=3
```
