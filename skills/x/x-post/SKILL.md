---
name: x-post
platform: x
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write a single X (Twitter) post for Support Agent 247 from a raw workflow
  idea or LinkedIn Master Draft using 21 proven hook formulas, counted with
  X's weighted character rules (<=280 standard or Premium fold-aware),
  humanized via brand/anti-slop.json, and gated by the 3-Question Publish Test.
---

# x-post (Track 1 — Single X Post)

Distills one sharp Shopify/WooCommerce automation claim, n8n mechanism, or operational receipt into a punchy X post that reads like an engineer talking to store owners.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Read `hooks.json` in this folder (all 21 X hook formulas + failure traps).
3. If the input is a LinkedIn Master Draft (`li-post`), do NOT summarize it. Extract the **single sharpest sentence or operational contrast** that survives completely on its own.
4. Never fabricate metrics. If a needed number is missing, insert `{{your number}}` and flag it in the receipt.

## The Shape of a Post on X

On X, Line 1 is most of the post:

```text
Line 1   The hook. Complete on its own. Under ~110 characters for one-glance mobile reading.
Line 2   Immediate payoff or operational proof (never setup for Line 3).
Rest     Only if every word earns its space. Short lines, blank line between ideas.
End      The last true sentence, or one specific operator question. Never both.
```

### X Weighted Character Rules
- **Standard cap:** 280 weighted characters (every URL counts as 23 chars; every emoji counts as 2; `…` counts as 2).
- **Premium long posts:** Up to 25,000 chars, but the timeline cuts at ~280 behind `"Show more"`. Put the full claim and hook strictly above the 280-character fold.
- **Sweet spot:** 1-3 crisp lines. Only go longer when the technical mechanism genuinely needs the space.

## What X's Ranker Rewards

Replies, quotes, and shares (DM/link copy) outweigh passive likes; mutes, blocks, and "not interested" hurt heavily. Write posts a Shopify/WooCommerce operator wants to quote, reply to with their own stack, or DM to their ops lead. Never write rage-bait or engagement-bait.

## The Loop

1. **Write 3 hook options from 3 different formulas** in `hooks.json`. Score each informally on Specificity, Stakes, Clarity, Direct Address, and Hook Fit (0-100); if none clears ~60, rewrite before drafting.
2. **Draft the post** using the winning hook and Support Agent 247's "Show, Don't Sell" voice.
3. **Verify X limits & lints:**
   - Weighted character count <= 280 (or fold cleanly placed <= 280 for Premium).
   - Zero label hooks (`"Hot take:"`, `"Unpopular opinion:"`, `"Quick one:"`).
   - Zero reflex bait (`"Thoughts?"`, `"Agree?"`, `"RT if you agree"`, `"Follow for more"`).
   - Hashtags: **0** (or 1 maximum if essential; hashtags leak clicks out of the post).
   - Links: **None in the main post** by default; draft a separate reply block for `supportagent247.com` links.
   - Mentions past char 280 on Premium long posts do not notify.
4. **Humanize (`x-human` pass):** Strip all banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), em dashes, and invisible chars.
5. **Run the 3-Question Publish Test:** `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
HOOK OPTIONS
1. #[ID] [Formula]   [Hook line]
2. #[ID] [Formula]   [Hook line]
3. #[ID] [Formula]   [Hook line]

Shipping #[ID]: [one-sentence reason]
```

```text
[Copy-ready X post]
```

```text
REPLY LINK (optional)
[Short link reply if directing to supportagent247.com]
```

```text
X POST RECEIPT
hook:          #[ID] [Formula Name]
length:        [X] / 280 weighted chars ([standard | premium fold])
hashtags:      [0 or 1]
links:         none in main post
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```

Nothing is posted automatically.
