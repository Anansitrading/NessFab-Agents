# NessFab Agents

Autonomous AI agent fleet for **New England Stainless Steel Fabrication (NessFab) Inc.** — a 35-year metal fabrication company based in Weymouth, MA.

## Architecture

Each agent lives in its own directory under `agents/` with the following file stack:

| File | Purpose |
|------|---------|
| `IDENTITY.md` | Name, avatar (emoji), one-sentence description |
| `SOUL.md` | Personality, voice, tone, ethical boundaries |
| `AGENTS.md` | System prompt, hard rules, memory protocols, safety limits |
| `TOOLS.md` | Tool usage notes, API references, environment variables |
| `HEARTBEAT.md` | Autonomous task checklist (runs every 15 minutes via cron) |
| `MEMORY.md` | Long-term storage for learned facts and patterns |

Shared context is in `user.md` at the repo root (company info, leadership, values).

## Agent Categories

### I. Lead Generation, Marketing & Brand (5 agents)
| # | Agent | Directory |
|---|-------|-----------|
| 01 | Q&A Content Worker | `agents/01-qa-content-worker/` |
| 02 | Reputation & Brand Monitor | `agents/02-reputation-brand-monitor/` |
| 03 | Seasonal Promotion Planner | `agents/03-seasonal-promotion-planner/` |
| 04 | TikTok Marketing Bot | `agents/04-tiktok-marketing-bot/` |
| 05 | Research & Newsletter Writer | `agents/05-research-newsletter-writer/` |

### II. Sales, Estimating & Quoting (9 agents)
| # | Agent | Directory |
|---|-------|-----------|
| 06 | Lead Intake & Qualifier | `agents/06-lead-intake-qualifier/` |
| 07 | PO & Email Intake Worker | `agents/07-po-email-intake/` |
| 08 | Quote Preparation Assistant | `agents/08-quote-prep-assistant/` |
| 09 | Historical Pricing Matcher | `agents/09-historical-pricing-matcher/` |
| 10 | Lead-Time Estimator | `agents/10-lead-time-estimator/` |
| 11 | Risk & Inconsistency Detector | `agents/11-risk-inconsistency-detector/` |
| 12 | Sales Narrative Generator | `agents/12-sales-narrative-generator/` |
| 13 | Price Tool Builder | `agents/13-price-tool-builder/` |
| 14 | Accounting Bot | `agents/14-accounting-bot/` |

### III. Operations, Engineering & Shop Floor (7 agents)
| # | Agent | Directory |
|---|-------|-----------|
| 15 | Job Packet Generator | `agents/15-job-packet-generator/` |
| 16 | Error & Rework Analyzer | `agents/16-error-rework-analyzer/` |
| 17 | Material Optimization Bot | `agents/17-material-optimization-bot/` |
| 18 | Design-for-Fabrication Checker | `agents/18-design-fabrication-checker/` |
| 19 | Maintenance Predictor | `agents/19-maintenance-predictor/` |
| 20 | Vendor & Supplier Assistant | `agents/20-vendor-supplier-assistant/` |
| 21 | Capacity Pressure Signal | `agents/21-capacity-pressure-signal/` |

### IV. Training, Knowledge & Content Monetization (5 agents)
| # | Agent | Directory |
|---|-------|-----------|
| 22 | NessFab General Info Bot | `agents/22-general-info-bot/` |
| 23 | Process Tutor | `agents/23-process-tutor/` |
| 24 | Micro-Training Generator | `agents/24-micro-training-generator/` |
| 25 | Course Builder Worker | `agents/25-course-builder/` |
| 26 | Customer Education AI | `agents/26-customer-education-ai/` |

### V. Strategy & Feedback Loop (2 agents)
| # | Agent | Directory |
|---|-------|-----------|
| 27 | Executive Insight Bot | `agents/27-executive-insight-bot/` |
| 28 | Post-Job Outcome Analyzer | `agents/28-post-job-outcome-analyzer/` |

## Heartbeat Setup (Cron)

Each agent's `HEARTBEAT.md` defines autonomous tasks. Install via cron:

```bash
# Example: Run agent heartbeat every 15 minutes
*/15 * * * * openclaw run --file ~/.openclaw/agents/<agent-name>/HEARTBEAT.md
```

## Phase 1 (Current)

- Agent identity and configuration files
- System prompts optimized for NessFab's business context
- Autonomous task definitions

## Phase 2 (Upcoming)

- Integration with live data sources (QuickBooks, email, shop floor systems)
- Deployment and monitoring
- Inter-agent communication protocols
