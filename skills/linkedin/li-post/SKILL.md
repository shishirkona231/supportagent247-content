---
name: li-post
platform: linkedin
track: track-1
role: master-draft
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write a LinkedIn Master Draft post for Support Agent 247 from a raw workflow
  idea, operational receipt, or client pain point using 21 proven hook formulas,
  adapted to brand/voice.md, humanized against brand/anti-slop.json, and gated
  by the 3-Question Publish Test (Claim it, Show it, Aim it). This post is the
  Track 1 Master Draft source for downstream X, Instagram, Facebook, and
  Pinterest repurposing.
---

# li-post (Track 1 — Master Draft Source)

Turns one raw n8n workflow breakdown, Shopify/WooCommerce ops pain point, or operational receipt into a copy-ready LinkedIn **Master Draft** in Support Agent 247's voice.

## Before You Write

1. **Load `brand/voice.md` and `brand/anti-slop.json`.** Follow the "Show, Don't Sell" strategy, tone dial, and banned-word rules strictly.
2. **Load `hooks.json` in this folder.** All 21 hook formulas, with templates, examples, use cases, and failure traps.
3. **Check for a real operational anchor.** If the input is thin (e.g., "write a post about AI for Shopify"), do not pad it with generic advice. Either ask one batched question — *which Shopify/WooCommerce bottleneck broke, what n8n/AI workflow fixed it, and what was the exact cost or time saved?* — or flag missing figures explicitly with `{{your number}}`. Never invent metrics or client names.

## The Shape

LinkedIn rewards dwell time, saves, and substantive operator comments:

```text
Line 1     The hook. Alone. Must survive the ~140-character mobile truncation.
Line 2     Immediate payoff or proof of Line 1 (never filler setup for Line 3).
Body       Short paragraphs (1-3 lines each), blank line between every block.
           Walk through the actual workflow, webhook, node logic, or failure mode.
The turn   One line that reframes the operational lesson for store owners.
Close      One specific diagnostic question or one low-friction offer. Never both.
```

- **Target length:** 900-1,300 characters. Under 400 reads as a stray thought; over 2,000 must earn every single line.
- **Role as Master Draft:** Structure the body cleanly so downstream Track 1 skills (`x-repurpose`, `ig-carousel`, `fb-post`, `pin-create`) can extract the core claim, mechanism, and numbers without rewriting from scratch.

## The Loop

1. **Generate 3 distinct hook options** using 3 different formulas from `hooks.json` (never 3 rewrites of the same formula). State which hook ships and why in one sentence.
2. **Draft the full LinkedIn post** on the strongest hook, anchored in a real Shopify/WooCommerce + n8n mechanism.
3. **Humanize (`li-human` pass):** Strip every banned cliché (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), zero em dashes (`—`), zero invisible characters, zero rhetorical one-word reveal lines ("The result?"), zero engagement bait ("Thoughts?", "Agree?").
4. **Run the 3-Question Publish Test:**
   - **Claim it:** Does Line 1 make one specific, falsifiable claim?
   - **Show it:** Does the body show the real workflow mechanism, node sequence, or operational receipt?
   - **Aim it:** Is it aimed directly at a Shopify or WooCommerce store owner/ops lead with one clear close?
5. **Output the copy-ready block + receipt** (never auto-publish).

## Rules That Make the Difference

- **One idea per post.** Two mechanisms = two separate posts.
- **Numbers over adjectives.** `"140 WISMO tickets"` beats `"tons of support volume"`. Flag unknown figures as `{{your number}}`.
- **No links in the post body.** LinkedIn suppresses outbound links. If linking to `supportagent247.com`, write a separate **First Comment** block.
- **0-3 hashtags maximum**, placed at the very bottom, only real searchable categories (e.g., `#Shopify`, `#WooCommerce`, `#n8n`).
- **No engagement bait.** Replace `"Thoughts?"` with a question only a store operator dealing with this exact workflow can answer.

## Output Format

```text
HOOK OPTIONS
1. #[ID] [Formula]   [Hook line 1]
2. #[ID] [Formula]   [Hook line 1]
3. #[ID] [Formula]   [Hook line 1]

Shipping #[ID]: [one-sentence rationale]
```

```text
[Copy-ready LinkedIn Master Draft]
```

```text
MASTER DRAFT RECEIPT
hook:          #[ID] [Formula Name]
length:        [exact character count] characters
links:         none in body (first comment draft included if applicable)
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list every {{your number}} needing real data]
repurpose-to:  x-post / x-thread · ig-carousel · fb-post · pin-create
```

## Example

Input: `"We replaced a Shopify store's $650/mo Zapier WISMO setup with a 7-node self-hosted n8n workflow"`

```text
HOOK OPTIONS
1. #17 Time Anchor   A Shopify store was paying $650/month in Zapier tasks just to answer "where is my order?"
2. #12 Comparison    $650/month on Zapier vs. 7 nodes on self-hosted n8n. Same Shopify webhook.
3. #3  Mistake       Most Shopify stores automate order lookup inside Zapier until one flash sale triples their bill.

Shipping #17: concrete monthly cost + exact store-owner pain point in under 100 characters.
```
