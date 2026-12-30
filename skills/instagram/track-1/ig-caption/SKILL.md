---
name: ig-caption
platform: instagram
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write an Instagram caption for a Support Agent 247 carousel, image, or Reel
  with a <=125-character "... more" fold line, natural Shopify/WooCommerce/n8n
  search keywords, single ask, <=5 targeted hashtags, alt text, Anti-AI-Slop
  humanization, and the 3-Question Publish Test.
---

# ig-caption (Track 1 — Instagram Caption)

Writes copy-ready Instagram captions that respect the 125-character mobile truncation, Instagram's December 2025 5-hashtag cap, and Instagram's caption-text search indexing.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. **Decide Job A vs. Job B first** (and state it in the receipt):
   - **Job A (Media already hooked them — Reels):** The Reel already hooked viewers in the first 2 seconds. Do NOT write a competing hook. Use Line 1 for the operational context + single ask, then put searchable Shopify/WooCommerce/n8n terms in the body.
   - **Job B (Caption does the heavy lifting — Carousels / Single Images):** Line 1 IS the hook: concrete, under 125 characters, stopping at a sharp cliff rather than mid-clause.

## The Shape

```text
Line 1      <= 125 characters visible before "... more".
            Job A: context + ask plainly. Job B: sharp operational hook.
            Never start with a greeting, hashtag, or emoji.
Body        2-6 short paragraphs separated by blank lines.
            Weave 2-3 natural search phrases into normal sentences (e.g.,
            "Shopify order automation", "WooCommerce n8n workflow", "WISMO tickets").
The Ask     ONE action only (save for your ops team, comment a 1-word keyword, or visit link in bio).
Hashtags    0-5 specific topic tags on their own bottom line (Instagram caps at 5).
```

- **Target length:** 300-800 characters (limit is 2,200; tight beats bloated).

## Hashtags & Search Rules

- **Max 5 hashtags** (Instagram officially capped hashtags at 5 on Dec 18, 2025; they are topic labels, not a reach hack). Never use `#viral`, `#fyp`, `#explorepage`, `#foryou`, or `#aiagency`.
- **Natural search phrases beat hashtags.** Write `"Shopify support automation"` in plain prose inside line 2-4 instead of burying `#shopifysupportautomation` at the bottom.
- **No raw URLs in captions** (Instagram captions are not clickable). Reference link in bio or write a separate **First Comment** note if needed.
- **One-word comment keyword only** if using a keyword CTA (e.g., `Comment WORKFLOW` — never `Comment "the n8n Shopify guide"`).
- **Alt text is mandatory** for carousels and single images (1-2 plain sentences describing the visual + on-image text).

## Quality Gate

1. Run through `ig-human` rules (`brand/anti-slop.json`: zero banned clichés, zero em dashes, zero emoji bullet lists, <=4 emojis per 100 chars).
2. Run the **3-Question Publish Test**: `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
[Copy-ready Instagram caption]

ALT TEXT: [1-2 plain sentences describing the image/cover slide]
```

```text
CAPTION RECEIPT
job:           [A - Reel carries hook | B - Caption carries hook]
visible:       [X] / 125 chars before "... more"
search-terms:  ["term 1", "term 2"]
ask:           [single clear CTA]
hashtags:      [0-5]
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```
