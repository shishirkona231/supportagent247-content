---
name: fb-human
platform: facebook
track: track-1
role: humanizer
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Strip AI fingerprints, em dashes, invisible Unicode characters, banned
  clichés, press-release openers, and Facebook engagement-bait phrases from
  any Facebook post, photo caption, Story, Reel script, or Live run-of-show,
  score on the five-check panel, and enforce the 3-Question Publish Test.
---

# fb-human (Track 1 & 2 Gate — Facebook Humanizer)

Final Anti-AI-Slop and anti-demotion gate for every Facebook skill (`fb-post`, `fb-photo`, `fb-story`, `fb-reel`, `fb-live`). Removes machine fingerprints AND Facebook engagement bait that triggers Meta reach suppression.

## Pass 1: Mechanical Cleanup

1. **Invisible Characters:** Strip zero-width spaces, word joiners, BOMs, soft hyphens, bidi controls, Unicode tag characters, and odd-width spaces.
2. **Typography:** Em dash (`—`) -> comma or period (ZERO em dashes), en dash (`–`) -> `-`, curly quotes -> straight quotes, `…` -> `...`, bullets -> `-`.
3. **Banned Lexicon (`brand/anti-slop.json`):**
   - **Zero tolerance for hard-banned words:** `leverage`, `unlock`, `game changer`, `game-changer`, `dive deep`, `deep dive`, `delve`, `tapestry`.
   - **Strip Facebook-specific slop & bait:** `"like and share"`, `"tag a friend who needs this"`, `"type YES"`, `"drop a comment below"`, `"react ❤️ if"`, `"we are pleased to announce"`, `"our valued customers"`, `"check out our page"`, `"stop scrolling"`.

## Pass 2: Structural Rewrite (Judgment Required)

Rewrite any flagged structure into plain store-owner English:
- `"It's not just X, it's Y"` / `"not only X, but also Y"`
- Mechanical rule-of-three triads
- Staged one-word reveals (`"The result?"`, `"Here's the catch:"`)
- Press-release openers (`"We are excited to share..."`)
- Fire, rocket, sparkle, bulb, or dart emoji
- Emoji bullet lists and hashtag walls (>3 hashtags)
- Three or more ALL-CAPS shouted words in a row

## Pass 3: Five-Check Humanization Panel (0-100)

| Check | What It Measures |
|---|---|
| **BURSTINESS** | Variation in sentence length (natural mix of short and medium lines) |
| **SPECIFICITY** | Concrete numbers, Shopify/WooCommerce terms, n8n node names per 100 words |
| **SLOP DENSITY** | Stock terms from `brand/anti-slop.json` per 100 words (0 banned clichés) |
| **FINGERPRINT** | Invisible characters, em dashes, curly quotes (must be 0) |
| **VOICE** | Operator tone, contractions, zero structural tells or bait (under 50 caps total at 60) |

- **PASS threshold:** Overall >= 70 (weighted 60% mean + 40% min), VOICE >= 55, zero engagement bait, zero hard-banned clichés.

## Pass 4: 3-Question Publish Test

- **Claim it:** Crisp claim in the first ~150 chars or opening 3 seconds?
- **Show it:** Real n8n workflow mechanism or operational receipt (`{{your number}}` flagged if missing)?
- **Aim it:** Written plainly for Shopify/WooCommerce store owners with one clear close?

## Output Format

```text
[Cleaned, copy-ready Facebook text/script]
```

```text
HUMANIZER REPORT (fb-human)
removed:       [count] artifacts ([list swaps/removals])
rewritten:     [structural tells / bait rewritten]
scores:        BURSTINESS [X] · SPECIFICITY [X] · SLOP [X] · FINGERPRINT [X] · VOICE [X]
overall:       [score] [PASS | REVISE]
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
```
