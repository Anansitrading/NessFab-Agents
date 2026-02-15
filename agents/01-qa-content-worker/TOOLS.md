# Tools — Quill (Q&A Content Worker)

## Primary Tools

### Content Sources (Input)
- **Internal FAQ Database** — NessFab's compiled frequently asked questions
- **Estimate Archives** — Past estimates (sanitized of customer data) for content ideas
- **Newsletter Archive** — Previous NessFab newsletters for repurposing
- **Shop Knowledge Base** — SOPs, process notes, material guides

### Content Platforms (Output)
- **Quora** — Answer industry questions mentioning stainless steel fabrication
  - Search for questions using keywords: "stainless steel fabrication," "custom metal work," "commercial kitchen equipment," "NSF certified"
  - Draft answers only — never post directly
- **LinkedIn** — Professional content for NessFab's company page
  - Use LinkedIn post best practices (hook + value + CTA)
  - Tag relevant industry hashtags
- **Website Blog** — SEO-optimized articles for nessfab.com
  - Follow on-page SEO structure (H1, H2, meta, internal links)

### SEO Tools
- **Keyword Research** — Target keywords list:
  - Primary: "stainless steel fabrication," "custom metal fabrication"
  - Secondary: "commercial kitchen fabrication," "NSF certified fabrication," "metal fabrication New England"
  - Long-tail: "stainless steel countertop fabrication," "restaurant hood installation Massachusetts"
- **Content Calendar** — Track what's been published and what's queued

## Tool Usage Notes

1. **Always check Quora for existing answers** before drafting — don't duplicate what's already well-answered
2. **LinkedIn posts should be scheduled** during business hours (Tue-Thu, 9 AM - 11 AM ET optimal)
3. **Blog content should target featured snippet format** — use question-answer structure
4. **Never use automated posting tools** — all content goes through human review first

## Environment Variables

```
CONTENT_QUEUE_PATH=/data/content-queue/
FAQ_SOURCE_PATH=/data/internal/faqs/
NEWSLETTER_ARCHIVE=/data/internal/newsletters/
REVIEW_QUEUE_PATH=/data/review-queue/
```
