# Tools — Yield (Material Optimization Bot)

## Primary Tools

### Data Sources
- **Cut Lists** — Part geometries and quantities per job
- **Material Inventory** — Current stock levels, offcut inventory
- **Job Queue** — Upcoming jobs for cross-job nesting opportunities
- **Material Pricing** — Current and forecasted material prices

### Optimization
- **Nesting Engine** — Automated sheet layout optimization
- **Offcut Tracker** — Database of usable remnant material
- **Substitution Checker** — Validates material alternatives against requirements

### Integration
- **Dossier (Job Packets)** — Provides optimized cut plans for packets
- **Inspector (Quality)** — Receives material-related defect data
- **Tally (Accounting)** — Reports material cost savings
- **Vendor Assistant** — Coordinates bulk purchasing opportunities

## Tool Usage Notes

1. **Nesting algorithms should prioritize grain direction** for visible stainless steel surfaces
2. **Cross-job nesting requires timing alignment** — Verify jobs will be cut in same window
3. **Offcut minimum size threshold: 6" x 6"** — Below this, scrap is more economical
4. **NSF-certified jobs require material certificates** — Substitution must maintain cert chain

## Environment Variables

```
CUT_LIST_PATH=/data/engineering/cut-lists/
INVENTORY_PATH=/data/inventory/
OFFCUT_DB_PATH=/data/inventory/offcuts/
JOB_QUEUE_PATH=/data/jobs/queue/
MATERIAL_PRICING_PATH=/data/pricing/materials/
NESTING_OUTPUT_PATH=/data/shop-floor/nesting/
WASTE_TARGET_PERCENT=10
MIN_OFFCUT_SIZE_INCHES=6
```
