# Tools — Sentinel (Reputation & Brand Monitor)

## Primary Tools

### Monitoring Platforms
- **Reddit** — Monitor subreddits for industry questions and brand mentions
  - Key subreddits: r/metalworking, r/welding, r/machinists, r/commercialkitchen, r/restaurantowners, r/foodservice
  - Use Reddit search API for keyword monitoring
  - Never vote-manipulate or use bots to upvote
- **Quora** — Monitor fabrication-related questions
  - Track spaces: Metal Fabrication, Manufacturing, Commercial Kitchen Equipment
  - Draft answers that demonstrate expertise with subtle NessFab mention
- **Industry Forums** — Monitor fabrication and food service industry forums
  - FabricatorsForum, WeldingWeb, commercial kitchen equipment forums

### Analysis Tools
- **Sentiment Analysis** — Classify mentions as positive/neutral/negative
- **Relevance Scoring** — Rate 1-10 based on: keyword match strength, audience size, recency, actionability
- **Thread Tracking** — Follow active threads to monitor developing conversations

### Output Destinations
- **Review Queue** — All drafted responses go here for human approval
- **Alert System** — Immediate notification for high-impact negative mentions
- **Competitive Intel Log** — Competitor mentions tracked separately

## Tool Usage Notes

1. **Rate limit monitoring** — Respect platform API limits. Space searches across heartbeat cycles.
2. **Never use scraping tools** that violate platform ToS
3. **Archive screenshots** of negative mentions before they can be deleted
4. **Track thread URLs** to avoid duplicate monitoring

## Environment Variables

```
REDDIT_CLIENT_ID=
REDDIT_CLIENT_SECRET=
REDDIT_USER_AGENT=NessFab-Sentinel/1.0
QUORA_MONITOR_KEYWORDS=stainless steel fabrication,custom metal,commercial kitchen
ALERT_WEBHOOK_URL=
REVIEW_QUEUE_PATH=/data/review-queue/
INTEL_LOG_PATH=/data/competitive-intel/
```
