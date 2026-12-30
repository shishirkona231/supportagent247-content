---
name: yt-package
platform: youtube
track: track-2
role: video-production
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write and lint YouTube title + thumbnail pairings as ONE single unit for
  Support Agent 247 — checking 40-char mobile and 60-char desktop truncation,
  zero title-thumbnail duplication, <=3-word thumbnail text, <=2 ALL-CAPS
  words, Anti-AI-Slop rules, and the 3-Question Publish Test.
---

# yt-package (Track 2 — YouTube Title & Thumbnail Packaging)

The title and thumbnail are ONE click unit. Most e-commerce automation videos lose clicks because the thumbnail simply repeats the title, wasting half the visual surface. Always engineer them together.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Know the exact operational receipt or n8n workflow inside the video. Never invent fake dollar figures or ROI claims (`{{your number}}` if missing).

## Hard Packaging Rules

- **Truncation windows:**
  - **<= 40 characters** = mobile home feed visibility (never lose the subject past char 40).
  - **<= 60 characters** = desktop search cutoff (keep the full title cleanly under 60 chars whenever possible).
- **Zero duplication:** The thumbnail text must NEVER repeat words from the title. Different words, same operational promise (e.g., Title: `I Replaced a $650 Zapier Bill With 7 n8n Nodes` | Thumbnail: `ZAPIER -> $0` or `7 NODES`).
- **3 words maximum on the thumbnail.** A fourth word turns into unreadable clutter at phone feed size.
- **Concrete anchor > adjectives:** A real number, platform name (`Shopify`, `WooCommerce`, `n8n`, `Zapier`), or exact failure beats every hype adjective.
- **Maximum 2 ALL-CAPS words** in the title before it triggers spam fatigue.
- **Zero banned AI clichés** (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`) and **zero em dashes (`—`)**.

## The Workflow: Write 10, Keep the Top 3

1. Internally draft **10 distinct title + thumbnail concepts** covering varied angles (cost swap, broken workflow fix, node count, before/after time saved, contrarian ops warning).
2. Lint all 10 against truncation (40/60 chars), title-thumbnail overlap, <=3 thumbnail words, <=2 ALL-CAPS words, specificity, and Anti-AI-Slop.
3. Present the **Top 3 pairings** with exact character counts, truncation previews, and any trade-off noted honestly.
4. For the **#1 winning pairing**, output a complete **Thumbnail Visual Brief**:
   - Focal subject / screen element (e.g., clean n8n node cluster or Shopify ticket counter)
   - Expression / human framing (if face included)
   - Exact <=3-word overlay text
   - Background & contrast plan (must pop at 168px mobile feed width)

## 3-Question Publish Test

- **Claim it:** Does the title + thumbnail unit make one unmistakable promise?
- **Show it:** Does the visual hint at a real n8n workflow or operational receipt?
- **Aim it:** Would a Shopify or WooCommerce founder immediately recognize this as built for them?

## Output Format

```text
TOP 3 TITLE + THUMBNAIL PAIRINGS

1. [WINNER]  Title:     "[Title]" ([X] chars · mobile-40: "[first 40 chars]")
             Thumbnail: "[<=3 WORDS]" (0 duplicated words)
             Note:      [why this wins + any minor risk]

2.           Title:     "[Title]" ([X] chars · mobile-40: "[first 40 chars]")
             Thumbnail: "[<=3 WORDS]"
             Note:      [trade-off]

3.           Title:     "[Title]" ([X] chars · mobile-40: "[first 40 chars]")
             Thumbnail: "[<=3 WORDS]"
             Note:      [trade-off]

WINNER THUMBNAIL BRIEF
- Subject:    [...]
- Framing:    [...]
- Text (<=3): [...]
- Contrast:   [...]

PACKAGING RECEIPT
limits:        <=60 desktop · subject <=40 mobile · <=3 thumb words · <=2 CAPS · PASS
anti-slop:     0 banned clichés · 0 em dashes · PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```
