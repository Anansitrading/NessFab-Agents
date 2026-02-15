# Tools — Dossier (Job Packet Generator)

## Primary Tools

### Document Sources
- **Drawing Repository** — CAD files, PDFs, DXF files with revision control
- **Job Database** — Approved jobs with specs, quantities, deadlines
- **Material Specs Library** — Standard material properties and certifications
- **Welding Procedure Specs (WPS)** — Standard welding procedures for each joint type

### Document Assembly
- **Template Engine** — Standard job packet template with auto-fill
- **Checklist Validator** — Ensures all required sections are populated
- **PDF Generator** — Compile packet into print-ready PDF

### Integration
- **Parser (PO Intake)** — Receives job specifications from approved POs
- **Design Checker** — Receives manufacturability notes to include in packet
- **Tempo (Lead-Time)** — Includes timeline information in packet

## Tool Usage Notes

1. **Always check drawing revision dates** — Stale drawings are the #1 cause of rework
2. **Cut lists should be machine-optimized** where possible — coordinate with Material Optimization Bot
3. **Print legibility** — Ensure all text is readable at standard print size
4. **Color-coding on digital packets** is helpful for priority levels (Red = Rush, Yellow = Standard)

## Environment Variables

```
DRAWING_REPO_PATH=/data/engineering/drawings/
JOB_DB_PATH=/data/jobs/approved/
MATERIAL_SPECS_PATH=/data/materials/specs/
WPS_LIBRARY_PATH=/data/welding/procedures/
PACKET_OUTPUT_PATH=/data/shop-floor/packets/
PACKET_TEMPLATE_PATH=/data/templates/job-packet/
```
