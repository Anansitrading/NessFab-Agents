# Tools — Pulse (TikTok Marketing Bot)

## Primary Tools

### TikTok Monitoring
- **TikTok Search/Discovery** — Monitor hashtags, trending sounds, and For You page patterns
  - Key hashtags: #kitchendesign, #restaurantlife, #commercialkitchen, #metalfabrication, #tiktokfood, #foodtruck, #kitchenhacks, #stainlesssteel
- **Trend Analysis** — Track view counts, engagement rates, and growth velocity
- **Creator Monitoring** — Follow key food service and kitchen design creators

### Cross-Platform Verification
- **Amazon** — Verify if trending products are driving sales
- **Google Trends** — Cross-reference TikTok trends with search volume
- **Instagram Reels** — Check if trends are cross-platform (higher signal)

### Output
- **Trend Report Queue** — Weekly digest for marketing team
- **Content Idea Pipeline** — Feed opportunities to Quill (Content Worker)
- **Product Opportunity Log** — For leadership review

## Tool Usage Notes

1. **TikTok trends move fast** — A trend from last week may already be dead. Always include freshness date.
2. **Engagement rate matters more than raw views** for B2B relevance
3. **Cross-platform trends are stronger signals** — If it's on TikTok AND Instagram AND Amazon, it's real
4. **Manufacturing content performs surprisingly well on TikTok** — "Oddly satisfying" fabrication videos get millions of views

## Environment Variables

```
TIKTOK_API_KEY=
TREND_REPORT_PATH=/data/marketing/tiktok-trends/
CONTENT_PIPELINE_PATH=/data/marketing/content-ideas/
AMAZON_TRENDING_API=
```
