---
name: li-carousel
platform: linkedin
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Build a LinkedIn PDF document carousel (8-12 slides, 1080x1350) for Support
  Agent 247 from a sequential n8n workflow, Shopify/WooCommerce audit, or
  before/after automation breakdown, complete with slide copy, cover hook,
  accompanying feed post, Anti-AI-Slop check, and 3-Question Publish Test.
---

# li-carousel (Track 1 — LinkedIn Document Post)

Document posts earn the highest dwell time on LinkedIn because every swipe counts as engagement. Use this skill when a Support Agent 247 idea has **real sequence** (n8n node-by-node walkthrough, before/after ops architecture, error-handling checklist). If the idea is a single claim without sequence, route it back to `li-post`.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Confirm the source has a sequential workflow, framework, or step-by-step teardown for Shopify/WooCommerce operators.
3. Never invent client metrics; flag missing numbers with `{{your number}}`.

## Structure (8-12 Slides)

Under 8 slides belongs in a text post; over 12 slides drops completion rate steeply.

```text
Slide 1      COVER       Hook in 6 words or fewer + 1 short line of promise.
Slide 2      THE STAKE   Why this Shopify/WooCommerce bottleneck costs money or hours (1 sentence).
Slides 3-N   STEPS       One node, step, or mechanism per slide.
                         Headline: 3-7 words. Body: max 25 words.
                         (If a slide needs a paragraph, split it into two slides.)
Slide N+1    RECAP       The entire workflow or checklist on one standalone screenshot-worthy slide.
Last Slide   CTA         One operator-to-operator ask (save, comment a keyword, or visit supportagent247.com).
```

## Slide Copy & Layout Rules

- **Slide 1 does 80% of the work.** 6 words max, high-contrast, readable at phone thumbnail size.
- **Number every slide** (`3/10`) so readers can see the finish line.
- **Max 25 words per body slide.** Show concrete node names, webhooks, triggers, or timing receipts.
- **Standalone Recap slide.** Make it clean enough that a Shopify founder screenshots and drops it into Slack for their ops team.
- **Brand footer on every slide:** small `supportagent247.com` mark in the bottom corner so screenshots carry attribution.
- **PDF render specs (for HTML-to-PDF or design pipeline):** 1080x1350 (4:5), one `<section>` per slide, `page-break-after: always`, minimum 28px body font, high contrast, single brand accent color, under 100 MB.

## Accompanying Feed Post

Every carousel needs a 2-4 line feed post above the PDF:
- Line 1 (<=140 chars): The operational hook that earns the first swipe.
- Line 2-3: What the reader gets inside the slides (no spoilers, no hype).
- Close: One ask. No links in body (put `supportagent247.com` links in the first comment).

## Quality Gate

1. Run both the slide copy and the feed post through `li-human` rules (`brand/anti-slop.json`: zero banned clichés, zero em dashes, zero engagement bait).
2. Verify the **3-Question Publish Test**:
   - **Claim it:** Does Slide 1 state a sharp, specific promise?
   - **Show it:** Do Slides 3-N show concrete n8n/Shopify/WooCommerce steps or receipts?
   - **Aim it:** Is it built specifically for Shopify/WooCommerce store owners with one clear CTA?

## Output Format

```text
CAROUSEL DECK · [N] SLIDES (1080x1350 PDF)

1/N  COVER   [<=6-word headline]
             [1-line promise]
2/N  STAKE   [1 sentence on operational cost]
3/N          [3-7 word headline]
             [<=25 words showing node/step/receipt]
...
N-1/N RECAP  [Compact standalone checklist]
N/N  CTA     [Single clear action]
```

```text
FEED POST COPY
[2-4 line humanized feed caption]

FIRST COMMENT (optional)
[Link to supportagent247.com workflow guide]
```

```text
CAROUSEL RECEIPT
slides:        [N] (all body slides <=25 words)
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```

Nothing is uploaded automatically. Human approves copy before PDF export and posting.
