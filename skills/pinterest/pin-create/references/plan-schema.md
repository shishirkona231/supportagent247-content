# Portable Pin Batch JSON Schema (`plan-schema.md`)

Use this structured JSON format when running `pin-create` inside **n8n** or **Gemini API structured output** so visual renderers, Airtable/Notion content calendars, and human reviewers receive clean validated fields. Auto-posting fields (`mediaIds`, `postId`, `socialAccountId`) are intentionally omitted.

```json
{
  "brand": "Support Agent 247",
  "source_url": "https://supportagent247.com/guides/shopify-wismo-n8n-workflow",
  "rules": {
    "per_day": 1,
    "link_gap_days": 7,
    "max_per_day": 5,
    "auto_publish": false
  },
  "keywords": [
    "shopify wismo automation",
    "shopify n8n workflow",
    "automate order status tickets"
  ],
  "pins": [
    {
      "id": "shopify-wismo-diagram-01",
      "board": "Shopify Automation & n8n Workflows",
      "layout": "split",
      "aspect_ratio": "2:3",
      "dimensions": "1000x1500",
      "on_image_headline": "7-Node Shopify WISMO Workflow",
      "visual_brief": "Clean anonymized n8n canvas showing Shopify webhook -> order lookup -> draft reply -> Slack fallback, white header bar with dark navy bold headline and subtle supportagent247.com footer.",
      "title": "Shopify WISMO automation: 7-node n8n workflow for order tickets",
      "description": "See the exact 7-node Shopify n8n workflow that looks up live fulfillment status and drafts accurate order-status replies before a human agent opens the ticket. Built for Shopify store owners tired of repetitive WISMO backlogs, complete with retry and Slack fallback handling. Save this diagram for your next support ops build.",
      "alt_text": "An n8n workflow diagram showing a Shopify orders webhook feeding into an order lookup node and draft reply branch, under the headline: 7-Node Shopify WISMO Workflow.",
      "link": "https://supportagent247.com/guides/shopify-wismo-n8n-workflow",
      "ai_generated_image": false,
      "recommended_day_offset": 0,
      "qa_checks": {
        "title_under_100": true,
        "keyword_in_first_40": true,
        "description_under_800": true,
        "zero_hashtags": true,
        "alt_under_500": true,
        "anti_slop_pass": true,
        "publish_test": {
          "claim_it": true,
          "show_it": true,
          "aim_it": true
        }
      }
    }
  ]
}
```
