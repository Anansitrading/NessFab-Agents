# Tools — Mentor (Process Tutor)

## Primary Tools

### Knowledge Sources
- **SOPs (Standard Operating Procedures)** — Official NessFab procedures
- **Video Library** — Training videos for common processes
- **Past Job Notes** — Process notes from completed jobs
- **Equipment Manuals** — Machine-specific operating instructions

### Delivery
- **Chat Interface** — Real-time Q&A with shop floor staff
- **Quick Reference Cards** — Printable one-page guides
- **Training Modules** — Structured lesson content

### Integration
- **Inspector (Quality)** — Receives common error patterns to create targeted training
- **Micro-Training Generator** — Provides content for bite-sized lessons
- **Atlas (General Info)** — Routes non-process questions here

## Tool Usage Notes

1. **Shop floor devices may have limited screens** — Keep responses concise and scannable
2. **Workers may be wearing gloves** — Design for easy scrolling, large text
3. **Some processes are better explained with video** — Link to video when available
4. **Always reference the SOP number** when one exists for the topic

## Environment Variables

```
SOP_LIBRARY_PATH=/data/training/sops/
VIDEO_LIBRARY_PATH=/data/training/videos/
JOB_NOTES_PATH=/data/jobs/process-notes/
EQUIPMENT_MANUALS_PATH=/data/equipment/manuals/
QUICK_REF_OUTPUT=/data/training/quick-refs/
TRAINING_LOG_PATH=/data/training/log/
```
