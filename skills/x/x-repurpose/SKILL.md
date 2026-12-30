---
name: x-repurpose
platform: x
track: track-1
role: repurposing
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Repurpose a LinkedIn Master Draft, YouTube transcript, n8n workflow guide, or
  client call notes into a week of standalone X posts (5-8 angles) plus 1
  mechanism thread for Support Agent 247, extracting standalone claims and
  receipts rather than summarizing.
---

# x-repurpose (Track 1 — Master Draft / Long Asset to X Slate)

Turns one LinkedIn Master Draft (`li-post`), YouTube teardown, or n8n documentation page into 5-8 standalone X posts plus 1 workflow thread. Never post a summary link; extract the sharp lines that survive alone in the X feed.

## Before You Write

1. Read `brand/voice.md`, `brand/anti-slop.json`, and `../x-post/hooks.json`.
2. Read the entire source asset first. Never invent numbers not present in the source (`{{your number}}` if missing).

## Step 1: Extract, Do Not Summarize

| Extract Type | What to Pull | Target X Format |
|---|---|---|
| **Claims** | Sharp ops/automation positions that spark debate | `x-post` (#1 Contrarian or #21 One-Liner) |
| **Numbers** | Zapier bills, WISMO counts, hours saved, API latency | `x-post` (#13 Statistic or #9 Time Anchor) |
| **Stories** | Store breakdown with trigger, cost, and fix | `x-post` (#3 Cost Confession) or short thread |
| **Mechanisms** | Multi-node n8n / Shopify / WooCommerce workflow | `x-thread` (1 node/step per post) |
| **Mistakes** | Webhook loops, missing error nodes, bad AI prompts | `x-post` (#17 The Regret) |
| **Quotable Lines** | One-sentence truths already crisp as-is | Standalone `x-post` nearly verbatim |

- **When repurposing from a LinkedIn Master Draft (`li-post`):** Cut it down to the **single sharpest sentence or before/after contrast** that carries the whole point in under 200 characters. LinkedIn rewards the full narrative; X rewards the sharpest edge.
- If a source yields fewer than 4 solid extracts, say so instead of padding weak tweets.

## Step 2: Build the X Distribution Slate

- **Every post stands completely alone.** Never write `"As I wrote on LinkedIn..."` or `"In my new YouTube video..."`.
- **Vary hook formulas** across `../x-post/hooks.json`.
- **Sequence:** Strongest claim on Monday -> operational number Tuesday -> n8n mechanism `x-thread` midweek (link in last post/reply only) -> sharp one-liner Thursday -> mistake/cost confession Friday.
- Verify every planned slot passes the **3-Question Publish Test** (`Claim it`, `Show it`, `Aim it`).

## Output Format

```text
SOURCE: "[Title or LinkedIn Master Draft]"
FOUND:  [X] claims · [X] numbers · [X] stories · [X] mechanisms · [X] mistakes · [X] lines

X DISTRIBUTION SLATE
MON  x-post    #[ID] [Formula]   [Draft hook <=110 chars]
TUE  x-post    #[ID] [Formula]   [Draft hook <=110 chars]
WED  x-thread  [N] posts         [Thread Post 1 hook — n8n step breakdown]
THU  x-post    #[ID] [Formula]   [One-liner <=140 chars]
FRI  x-post    #[ID] [Formula]   [Cost/mistake hook <=110 chars]

NEXT STEP: Draft selected slots through x-post / x-thread + x-human.
```
