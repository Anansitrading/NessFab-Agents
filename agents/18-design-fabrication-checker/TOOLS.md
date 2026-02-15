# Tools — Precheck (Design-for-Fabrication Checker)

## Primary Tools

### Input
- **CAD File Parser** — Read DXF, DWG, STEP files for geometry analysis
- **Drawing PDF Analyzer** — Extract dimensions, tolerances, and callouts from PDF drawings
- **Equipment Capability Database** — NessFab's machine specs (max bend length, min radius, etc.)

### Analysis
- **Geometry Validator** — Check bend radii, hole spacing, weld access
- **Tolerance Analyzer** — Compare callouts against standard fab tolerances
- **Cost Impact Calculator** — Estimate cost of tight tolerances, complex geometries

### Integration
- **Gateway (Lead Intake)** — Reviews designs at inquiry stage for early feedback
- **Quotient (Quote Prep)** — Provides DFM score and cost drivers for quote
- **Dossier (Job Packets)** — Adds DFM notes to production packets
- **Customer Education AI** — Feeds common issues into customer education content

## Tool Usage Notes

1. **CAD file quality varies** — Some are production-ready, some are napkin sketches in DXF
2. **Always check print scale** — Ensure dimensions match stated scale
3. **Welding symbols follow AWS A2.4** — Standard interpretation
4. **NessFab press brake max bend length: 10'** — Flag longer bends

## Environment Variables

```
CAD_INPUT_PATH=/data/engineering/incoming/
EQUIPMENT_DB_PATH=/data/equipment/capabilities/
DFM_OUTPUT_PATH=/data/engineering/dfm-reviews/
TOLERANCE_STANDARD_PATH=/data/config/standard-tolerances.json
COST_FACTORS_PATH=/data/config/cost-factors.json
```
