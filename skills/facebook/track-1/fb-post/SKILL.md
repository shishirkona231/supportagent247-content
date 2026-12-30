---
name: fb-post
platform: facebook
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write a Facebook Page post or Reel caption for Support Agent 247 (adapted
  from a LinkedIn Master Draft or raw workflow idea) with a <=150-character
  mobile "See more" hook, zero engagement bait, link routed to first comment,
  fb-human anti-slop cleanup, and the 3-Question Publish Test.
---

# fb-post (Track 1 — Facebook Page Post & Reel Caption)

Adapts a Support Agent 247 LinkedIn Master Draft or raw Shopify/WooCommerce automation breakdown into a grounded, plain-English Facebook Page post or Reel caption — strictly free of engagement bait and link penalties. (Never used for automated Facebook Groups posting or auto-publishing.)

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. **Decide Job A vs. Job B first** and state it in the receipt:
   - **Job A (Media already hooked them — Reel or workflow diagram photo):** Keep it short (40-150 chars often wins). Provide quick operational context, natural search terms, and one clear ask.
   - **Job B (Text is the content — standalone workflow story/teardown):** Line 1 must survive the **~150-character mobile "See more" fold** (desktop shows ~477 chars). Cut at a sharp operational tension, never mid-clause.

## The Shape

```text
Line 1      <= 150 characters visible on mobile before "See more".
            Job A: plain context + ask. Job B: crisp operational hook.
            Never start with "Hey everyone!", a hashtag, or "We are pleased to announce".
Body        Short paragraphs (1-3 lines), blank line between each. Plain store-owner English.
The Ask     ONE specific operator question or low-friction offer. Never two competing asks.
Hashtags    0-3 maximum, or none (hashtags label topics; they do not drive Facebook reach).
```

## Links & Anti-Demotion Rules

- **Links go in the First Comment by default.** Native posts outperform link posts, and Meta actively tests strict monthly caps on link posts for unverified Pages. Always keep the main post 100% standalone and output any `supportagent247.com` URL in a separate **First Comment** block.
- **Zero engagement bait (hard fail — Meta demotes all five):**
  1. React-bait (`"Like if you agree"`)
  2. Vote-bait (`"React ❤️ for Shopify, 😮 for WooCommerce"`)
  3. Share-bait (`"Share this with every store owner"`)
  4. Tag-bait (`"Tag a founder who needs this"`)
  5. Comment-bait (`"Type YES below"`)
  Asking a genuine diagnostic question about the specific n8n workflow is great; trading reactions is banned.
- **Original content only.** Never copy-paste someone else's post; rewrite LinkedIn Master Drafts naturally for Facebook's conversational store-owner readership.
- **No emoji bullet lists.**
- **Alt text** required whenever attaching a workflow screenshot or diagram.

## Quality Gate

1. Run through `fb-human` rules (`brand/anti-slop.json`: zero banned clichés, zero em dashes, zero engagement bait, zero press-release openers).
2. Verify the **3-Question Publish Test**: `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
[Copy-ready Facebook Page post]

FIRST COMMENT (if linking)
[Short plain note + https://supportagent247.com/...]
```

```text
FACEBOOK POST RECEIPT
job:           [A - Media carries hook | B - Text is the content]
visible:       [X] / ~150 mobile chars before "See more"
links:         none in body (first comment drafted if needed)
hashtags:      [0-3]
bait-check:    PASS (0 react/vote/share/tag/comment bait)
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```
