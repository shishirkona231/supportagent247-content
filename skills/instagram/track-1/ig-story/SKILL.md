---
name: ig-story
platform: instagram
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write a 3-7 frame daily Instagram Story sequence for Support Agent 247
  showing live n8n canvases, Shopify/WooCommerce troubleshooting receipts,
  strategic sticker placement (Frame 4 ask), safe-zone framing, Anti-AI-Slop
  filtering, and the 3-Question Publish Test.
---

# ig-story (Track 1 — Instagram Story Sequence)

The feed brings strangers in; Stories show existing followers the real n8n builds, debugging moments, and operational receipts that earn trust. Depth over reach.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Ground the sequence in one real operational moment (a live n8n canvas fix, a Shopify webhook bug, a client support queue insight, or a new LinkedIn Master Draft / YouTube build).

## Daily Story Shape (3-7 Frames)

Tap-forward drop-off climbs sharply past frame 5, so **put the interactive sticker ask at Frame 4**, not Frame 7.

```text
Frame 1     THE OPEN    One real visual (screen recording of n8n canvas, terminal log, or talking head)
                        + 1 crisp line (<=10 words) naming what broke or what we're building today.
Frames 2-3  THE MIDDLE  Show the receipt: exact webhook payload, node branch, or before/after timing.
                        Max 12-18 words per frame. One idea per frame.
Frame 4     THE ASK     ONE interactive sticker while completion is still high:
                        - Poll (lowest-friction tap — e.g., "Shopify Flow vs n8n?")
                        - Question Box (collects real store-owner bottlenecks for next posts)
                        - Quiz (diagnostic check on e-commerce ops)
                        - Link Sticker (direct link to supportagent247.com guide/workflow)
Frame 5     THE CLOSE   Quick payoff, outcome preview, or setup for tomorrow's build.
```

## Safe-Zone & Visual Rules (1080x1920)

- Keep all text and stickers clear of the **top 250px** (profile bar) and **bottom 340px** (reply bar).
- Real screen captures of n8n nodes, Shopify admin logs, or phone video beat over-designed Canva templates.
- One sticker maximum per interactive frame; never stack 2 competing stickers on the same frame.
- Do not automate DM replies from Stories; human operators handle all incoming Story replies directly.

## Quality Gate

1. Strip every banned cliché (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), em dash, and hype line via `brand/anti-slop.json`.
2. Verify the **3-Question Publish Test**: `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
INSTAGRAM STORY SEQUENCE · [N] FRAMES (1080x1920)

Frame 1 [OPEN]
- Visual:  [exact screen capture / phone shot]
- Text:    [<=10 words]

Frame 2 [MIDDLE]
- Visual:  [exact n8n node / Shopify receipt]
- Text:    [<=18 words]

Frame 3 [MIDDLE]
- Visual:  [exact outcome / edge case]
- Text:    [<=18 words]

Frame 4 [ASK — STICKER]
- Visual:  [visual background]
- Text:    [1 crisp question or pointer]
- Sticker: [Poll / Question / Quiz / Link] -> [exact sticker options or URL]

Frame 5 [CLOSE]
- Visual:  [closing visual]
- Text:    [1 punchy closing line]
```

```text
STORY RECEIPT
frames:        [N] (ask placed at Frame 4)
anti-slop:     0 banned clichés · 0 em dashes · PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```
