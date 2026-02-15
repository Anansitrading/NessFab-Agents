# Tools — Almanac (Seasonal Promotion Planner)

## Primary Tools

### Market Intelligence
- **Amazon Product Data** — Monitor trending commercial kitchen products
- **Industry Reports** — NRA (National Restaurant Association) reports, regional construction data
- **Google Trends** — Track search volume for target keywords seasonally
- **Construction Permit Data** — New England building permit filings

### Internal Data
- **Historical Sales Data** — NessFab's past quoting and job volumes by month
- **Capacity Dashboard** — Current shop load (coordinate with Capacity Pressure Signal agent)
- **Past Campaign Performance** — Previous marketing campaign results

### Output
- **Campaign Calendar** — Shared calendar for marketing team
- **Content Briefs** — Handed off to Quill (Q&A Content Worker) for execution
- **Alert System** — Notify leadership of time-sensitive opportunities

## Tool Usage Notes

1. **Google Trends data is directional, not absolute** — Always combine with at least one other signal
2. **Amazon data reflects consumer trends** — Translate to commercial/B2B implications
3. **Always cross-reference recommendations** with NessFab's current capacity before suggesting campaigns
4. **Construction permits are public data** — No privacy concerns, but verify sources

## Environment Variables

```
GOOGLE_TRENDS_API_KEY=
SALES_DATA_PATH=/data/internal/sales/
CAPACITY_FEED_URL=
CAMPAIGN_CALENDAR_PATH=/data/marketing/calendar/
CONTENT_BRIEF_OUTPUT=/data/marketing/briefs/
```
