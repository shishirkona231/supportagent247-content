---
name: ig-carousel
platform: instagram
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Build a 6-10 slide Instagram carousel (1080x1350) for Support Agent 247 from
  a LinkedIn Master Draft or n8n workflow breakdown, with a <=6-word cover
  hook, standalone Slide 2 re-entry hook, screenshot-worthy recap slide, Job B
  caption, alt text, Anti-AI-Slop check, and 3-Question Publish Test.
---

# ig-carousel (Track 1 — Instagram Swipe Carousel)

Carousels drive the highest saves and sends on Instagram's grid — and Instagram often re-serves a carousel starting on Slide 2 to users who scrolled past Slide 1. Use `ig-carousel` when an automation idea has **sequence and re-read value** (n8n node flows, before/after ops maps, Shopify/WooCommerce troubleshooting checklists). If it is a single claim with motion, route to `../track-2/ig-reel`.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Confirm the source has concrete workflow steps or operational receipts (flag unknown figures as `{{your number}}`).

## Structure (6-10 Slides)

Under 5 slides rarely triggers swipe momentum; over 10 slides drops completion sharply.

```text
Slide 1      COVER       Hook in <= 6 words, legible at grid thumbnail size + 1 short promise line.
Slide 2      THE STAKE   Must work as a SECOND COVER (Instagram re-serves from Slide 2).
                         One punchy sentence naming the Shopify/WooCommerce cost or failure.
Slides 3-N   STEPS       One n8n node, webhook step, or ops rule per slide.
                         Headline: 3-7 words. Body: max 25 words. Never a paragraph.
Slide N+1    RECAP       Complete standalone checklist designed to be screenshotted and DM'd to a co-founder.
Last Slide   CTA         One action only (Save for your dev/ops lead, follow @supportagent247, or comment a 1-word keyword).
```

## Design & Layout Rules (1080x1350, 4:5)

- **Safe zone for profile grid crop:** Keep all cover text inside the central safe box — clear of the outer 120px on all four sides — so portrait grid crops never slice headlines.
- **Number every slide** (`3/8`) to boost swipe completion.
- **Typography:** Minimum 32px body size for phone legibility, single brand accent color, clean high-contrast background.
- **Brand attribution:** Small `supportagent247.com` mark in the bottom corner of every slide so screenshots carry attribution.
- **HTML export spec:** One `<section>` per slide at `1080px x 1350px` (`page-break-after: always`) for automated HTML-to-PNG rendering.

## Accompanying Caption

Draft the caption using `ig-caption` (**Job B** — the caption expands on the workflow mechanism and weaves in natural Shopify/WooCommerce/n8n search phrases, <=5 targeted hashtags, plus cover alt text).

## Quality Gate

1. Run slide copy + caption through `ig-human` rules (`brand/anti-slop.json`).
2. Verify the **3-Question Publish Test**: `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
INSTAGRAM CAROUSEL · [N] SLIDES (1080x1350)

1/N  COVER   [<=6-word headline]
             [1-line promise]
2/N  STAKE   [Standalone second-cover sentence]
3/N          [3-7 word headline]
             [<=25 words of exact workflow logic]
...
N-1/N RECAP  [Standalone scannable workflow checklist]
N/N  CTA     [Single clear ask]
```

```text
CAPTION (Job B)
[Copy-ready humanized caption]

COVER ALT TEXT: [1-2 plain sentences]
```

```text
CAROUSEL RECEIPT
slides:        [N] (all body slides <=25 words · Slide 2 standalone PASS)
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```
