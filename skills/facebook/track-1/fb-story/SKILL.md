---
name: fb-story
platform: facebook
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Plan a 3-7 frame daily Facebook Story sequence for Support Agent 247 showing
  behind-the-scenes n8n builds, Shopify/WooCommerce ops tips, explicit Facebook
  sticker placement (avoiding broken Instagram cross-post stickers), safe-zone
  text rules, Anti-AI-Slop cleanup, and the 3-Question Publish Test.
---

# fb-story (Track 1 — Facebook Story Sequence)

24-hour, low-production visual updates for existing Facebook Page followers. Plan Facebook Stories explicitly rather than blindly cross-posting Instagram Stories (many Instagram interactive stickers do not carry over cleanly to Facebook).

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Anchor the sequence in one real Support Agent 247 build, debugging receipt, or store-owner pain point.

## Daily Shape (3-7 Frames, 1080x1920)

```text
Frame 1      OPEN       What we are building or fixing today (1 real n8n/Shopify capture + 6-10 words).
Frames 2-4   BODY       Behind-the-scenes steps: trigger, webhook payload, failure edge case, or timing receipt.
Frame 5      INTERACT   ONE Facebook-native sticker:
                        - Poll (easy tap — e.g., "Shopify or WooCommerce?")
                        - Question (collects real ops headaches for upcoming posts)
                        - Link Sticker (direct to supportagent247.com guide)
Frame 6      ASK        One clear next step (check today's post, save the workflow, or visit supportagent247.com).
```

## Safe-Zone & Rules

- **One idea per frame**, readable in ~2 seconds (**6-10 words of overlay text max**).
- **Safe zone on 1080x1920:** Keep text and stickers out of the **top 250px** and **bottom 340px** where the Page header and reply bar sit.
- Real screen recordings and phone shots beat over-polished ad graphics.
- Human operators handle all incoming Messenger replies directly (no automated DM scripts).

## Quality Gate

1. Strip banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`) and em dashes via `brand/anti-slop.json`.
2. Verify the **3-Question Publish Test**: `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
FACEBOOK STORY SEQUENCE · [N] FRAMES (1080x1920)

Frame 1 [OPEN]
- Visual:  [real n8n canvas / Shopify admin screen]
- Text:    [6-10 words]

Frame 2-4 [BODY]
- Visual:  [step / receipt]
- Text:    [6-10 words]

Frame 5 [INTERACT]
- Visual:  [background]
- Text:    [short prompt]
- Sticker: [Facebook Poll / Question / Link] -> [details]

Frame 6 [ASK]
- Visual:  [closing visual]
- Text:    [single clean CTA]
```

```text
FB STORY RECEIPT
frames:        [N] (Facebook-native stickers only · inside safe zone)
anti-slop:     0 banned clichés · 0 em dashes · PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```
