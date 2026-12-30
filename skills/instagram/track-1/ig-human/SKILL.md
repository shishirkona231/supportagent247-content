---
name: ig-human
platform: instagram
track: track-1
role: humanizer
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Strip AI fingerprints, em dashes, invisible Unicode characters, banned
  clichés, and Instagram caption/voiceover slop from any Instagram caption,
  carousel, Story, or Reel script, score it on the five-check panel, and
  enforce the Support Agent 247 3-Question Publish Test.
---

# ig-human (Track 1 & 2 Gate — Instagram Humanizer)

Captions are short and Reel scripts are spoken out loud on camera. A stiff AI sentence sticks out immediately in a 500-character caption or makes the speaker stumble on Take 1. Run every Instagram draft (`ig-caption`, `ig-carousel`, `ig-story`, `ig-reel`) through this gate before shipping.

## Pass 1: Mechanical Cleanup

1. **Invisible Characters:** Delete zero-width spaces, word joiners, soft hyphens, BOMs, invisible separators, and odd-width spaces.
2. **Typography:** Em dash (`—`) -> comma or period (ZERO em dashes), en dash (`–`) -> `-`, curly quotes -> straight quotes, `…` -> `...`, fancy bullets -> `-`.
3. **Banned Lexicon (`brand/anti-slop.json`):**
   - **Zero tolerance for hard-banned words:** `leverage`, `unlock`, `game changer`, `game-changer`, `dive deep`, `deep dive`, `delve`, `tapestry`.
   - **Strip Instagram-specific slop:** `"stop scrolling"`, `"in today's video"`, `"wait until the end"`, `"follow for more"`, `"tag someone who needs this"`, `"double tap if you agree"`, `"the algorithm loves"`, `"run don't walk"`, `"save this before it's gone"`.

## Pass 2: Structural Rewrite (Judgment Required)

Rewrite every flagged pattern into plain spoken operator English:
- `"It's not just X, it's Y"` / `"not only X, but also Y"`
- Rule-of-three triads
- One-word rhetorical reveals (`"The result?"`, `"Here's the secret:"`)
- Video preambles (`"Hey guys, in this Reel I'm going to show you..."`)
- Emoji bullet lists (never open consecutive lines with emoji)
- Three or more ALL-CAPS shouted words in a row
- Hashtag walls (>5 hashtags fails Instagram's cap)
- Spoken tongue-twisters (read Reel lines aloud mentally; shorten any clause over ~14 words)

## Pass 3: Five-Check Humanization Panel (0-100)

| Check | What It Measures | Failure Pattern |
|---|---|---|
| **BURSTINESS** | Sentence-length variation | Flat, uniform rhythm |
| **SPECIFICITY** | Concrete numbers, n8n nodes, Shopify/WooCommerce terms | Abstract buzzwords, zero receipts |
| **SLOP DENSITY** | Hits from `brand/anti-slop.json` | Any banned word or IG slop phrase |
| **FINGERPRINT** | Invisible chars, em dashes, curly quotes | Any em dash or watermark char |
| **VOICE** | Spoken contractions, practitioner tone, zero structural tells | Sounds like a corporate brochure or guru |

- **Overall:** `0.60 * mean(5 checks) + 0.40 * min(5 checks)`.
- **PASS threshold:** Overall >= 70, no check < 55, zero banned clichés.

## Pass 4: 3-Question Publish Test

- **Claim it:** Crisp first line / 2-second hook?
- **Show it:** Real workflow mechanism or operational receipt (`{{your number}}` flagged if missing)?
- **Aim it:** Aimed at Shopify/WooCommerce store owners with one clear CTA?

## Output Format

```text
[Cleaned, copy-ready Instagram text/script]
```

```text
HUMANIZER REPORT (ig-human)
removed:       [count] artifacts ([list swaps/removals])
rewritten:     [structural tells rewritten]
scores:        BURSTINESS [X] · SPECIFICITY [X] · SLOP [X] · FINGERPRINT [X] · VOICE [X]
overall:       [score] [PASS | REVISE]
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
```
