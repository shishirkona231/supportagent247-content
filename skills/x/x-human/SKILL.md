---
name: x-human
platform: x
track: track-1
role: humanizer
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Strip AI fingerprints, em dashes, invisible Unicode characters, banned
  clichés, and X-specific thread/repost boilerplate from any X post or thread,
  score it on the five-check panel (with short-post adjustments), and enforce
  the Support Agent 247 3-Question Publish Test.
---

# x-human (Track 1 — X Humanizer & Anti-Slop Gate)

On X, a single post is <= 280 characters, so one em dash or AI cliché dominates the entire screen and invites `"chatgpt ahh post"` replies. Run every `x-post` and `x-thread` through this gate before output.

## Pass 1: Mechanical Cleanup

1. **Invisible Characters:** Delete zero-width spaces, word joiners, soft hyphens, BOMs, invisible separators, and odd spaces (preserving legitimate ZWJ inside compound emoji only).
2. **Typography:**
   - Em dash (`—`) -> comma, period, or colon (zero em dashes allowed).
   - En dash (`–`) -> `-`, curly quotes -> straight quotes, `…` -> `...`, bullets -> `-`.
3. **Banned Lexicon (`brand/anti-slop.json`):**
   - **Zero tolerance for hard-banned words:** `leverage`, `unlock`, `game changer`, `game-changer`, `dive deep`, `deep dive`, `delve`, `tapestry`.
   - Strip all X-specific boilerplate: `"A thread 🧵"`, `"Here's a thread"`, `"If you found this thread helpful"`, `"Repost the first post"`, `"RT if you agree"`, `"Like and bookmark for later"`, `"Let that sink in"`, `"Read that again"`, `"Follow me for more AI tips"`.

## Pass 2: Structural Rewrite (Judgment Required)

Rewrite any flagged structure while preserving technical precision:
- `"It's not just X, it's Y"` / `"not only X, but also Y"`
- Mechanical rule-of-three triads
- One-word rhetorical reveal lines (`"The result?"`, `"The catch?"`)
- Thread preambles (`"In this thread I'm going to show you..."`)
- Two consecutive lines opening with emoji
- Three or more ALL-CAPS shouted words in a row
- Three or more hashtags (keep 0-1 max on X)
- Reflex bait (`"Thoughts?"`, `"Agree?"`, `"Bookmark this!"`)

## Pass 3: Five-Check Humanization Panel (0-100)

| Check | What It Measures | Short-Post Rule (<25 words or <4 sentences) |
|---|---|---|
| **BURSTINESS** | Sentence-length variation | Mark `n/a` under 4 sentences (do not inflate or penalize) |
| **SPECIFICITY** | Concrete numbers, n8n/Shopify/WooCommerce terms | Mark `n/a` under 25 words; still require >=1 concrete noun/number |
| **SLOP DENSITY** | Hits from `brand/anti-slop.json` | Always scored (must be 0 banned clichés) |
| **FINGERPRINT** | Invisible chars, em dashes, ellipses | Always scored (0 em dashes required) |
| **VOICE** | Contractions, operator voice, zero structural tells | Always scored (structural-tell check active even on short posts) |

- **Overall:** `0.60 * mean(active checks) + 0.40 * min(active checks)`.
- **PASS threshold:** Overall >= 70, no active check < 55, zero hard-banned clichés.
- Always state `"scored on X of 5 checks"` when short-post rules apply.

## Pass 4: 3-Question Publish Test

- **Claim it:** Sharp, falsifiable hook in Line 1?
- **Show it:** Real n8n / Shopify / WooCommerce mechanism or operational receipt?
- **Aim it:** Written specifically for store owners/ops leads with zero fluff or bait?

## Output Format

```text
[Cleaned, copy-ready X post or thread]
```

```text
HUMANIZER REPORT (x-human)
removed:       [count] artifacts ([list swaps/removals])
rewritten:     [structural tells fixed]
scores:        BURSTINESS [X|n/a] · SPECIFICITY [X|n/a] · SLOP [X] · FINGERPRINT [X] · VOICE [X]
panel:         scored on [X] of 5 checks · overall [score] [PASS | REVISE]
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
```
