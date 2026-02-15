# Tools — Tempo (Lead-Time Estimator)

## Primary Tools

### Data Sources
- **Historical Delivery Data** — Actual ship dates (not promised dates) for all past jobs
- **Shop Capacity Dashboard** — Real-time shop load percentage and queue depth
- **Material Inventory** — Current stock levels for common materials
- **Vendor Lead Times** — Current delivery timelines from material suppliers

### Analysis
- **Duration Predictor** — Statistical model based on operation mix and historical actuals
- **Capacity Calculator** — Adjusts base timeline for current shop loading
- **Material Availability Checker** — Verifies whether needed materials are in stock

### Integration
- **Quotient (Quote Prep)** — Receives timeline requests, feeds back date ranges
- **Capacity Pressure Signal** — Shares load data, receives capacity alerts
- **Vendor Assistant** — Sources material availability information

## Tool Usage Notes

1. **Actual ship dates are sacred** — Never substitute promised dates for actual delivery data
2. **Shop capacity fluctuates daily** — Use rolling 5-day average for stability
3. **Material lead times from vendors are often optimistic** — Add 15% buffer based on historical vendor performance
4. **Holiday and vacation periods** need manual flagging — they're not in the standard model

## Environment Variables

```
DELIVERY_HISTORY_DB=/data/jobs/delivery-actuals/
SHOP_CAPACITY_FEED=
MATERIAL_INVENTORY_PATH=/data/inventory/
VENDOR_LEAD_TIMES_PATH=/data/vendors/lead-times/
ESTIMATE_OUTPUT_PATH=/data/estimates/lead-time/
CAPACITY_BUFFER_DAYS=2
MATERIAL_BUFFER_PERCENT=0.15
```
