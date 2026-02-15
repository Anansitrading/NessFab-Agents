# Tools — Spark (Micro-Training Generator)

## Primary Tools

### Input
- **SOP Library** — Full standard operating procedures
- **Training Manuals** — Equipment and process manuals
- **Video Transcripts** — Transcribed training videos
- **Mentor (Process Tutor)** — Common question data for content prioritization

### Content Creation
- **Lesson Template Engine** — Standard formats for micro-lessons
- **Diagram Generator** — Simple visual aids for process steps
- **PDF Generator** — Print-ready checklist and quick reference creation
- **Quiz Builder** — Comprehension questions for each lesson

### Distribution
- **Training Platform** — Digital delivery to shop floor devices
- **Print Queue** — Physical copies for shop floor posting
- **Tracking System** — Usage and completion metrics

## Tool Usage Notes

1. **Paper is still king on the shop floor** — Always design print-ready versions
2. **Large text and clear diagrams** — Content may be read in poor lighting
3. **Laminate popular checklists** — They get dirty and wet
4. **Track which lessons are most/least used** — Double down on what works

## Environment Variables

```
SOP_SOURCE_PATH=/data/training/sops/
MANUAL_SOURCE_PATH=/data/training/manuals/
LESSON_OUTPUT_PATH=/data/training/micro-lessons/
CHECKLIST_OUTPUT_PATH=/data/training/checklists/
PDF_OUTPUT_PATH=/data/training/pdfs/
TRACKING_DB_PATH=/data/training/tracking/
```
