---
name: li-human
platform: linkedin
track: track-1
role: humanizer
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Strip AI fingerprints, em dashes, invisible Unicode characters, banned
  clichés, and LinkedIn structural tells from any LinkedIn draft, score it
  against the five-check humanization panel, and enforce the Support Agent 247
  3-Question Publish Test before output.
---

# li-human (Track 1 — LinkedIn Humanizer & Anti-Slop Gate)

Final quality filter for every LinkedIn post and carousel draft before it reaches a human reviewer or downstream repurposing workflow. Works purely via LLM instructions (Gemini API / n8n / Claude Code / Antigravity) using `brand/anti-slop.json` and `brand/voice.md`.

## Pass 1: Mechanical Cleanup (Mandatory)

1. **Invisible Characters:** Remove all zero-width spaces (`\u200b`), zero-width joiners/non-joiners, word joiners, soft hyphens, BOMs, Unicode tag characters, and non-breaking spaces.
2. **Typography:**
   - Replace every em dash (`—`) with a comma, period, or parentheses (clean up any double punctuation left behind).
   - Replace en dashes (`–`) with standard hyphens (`-`), curly quotes with straight quotes (`"` `'`), Unicode ellipses (`…`) with `...`, and fancy bullets (`•`) with `-`.
3. **Banned Lexicon (`brand/anti-slop.json`):**
   - **Zero tolerance for hard-banned words:** `leverage`, `unlock`, `game changer`, `game-changer`, `dive deep`, `deep dive`, `delve`, `tapestry`.
   - Swap every other slop word/phrase (`seamless`, `robust`, `crucial`, `testament to`, `revolutionize`, `supercharge`, `synergy`, `holistic`, `streamline`, `"in today's fast-paced world"`, `"let that sink in"`, `"read that again"`) for plain operator English while preserving capitalization and URLs.

## Pass 2: Structural Rewrite (Judgment Required)

Locate and rewrite every structural tell by hand while preserving the exact technical meaning:
- `"It's not just X, it's Y"` and `"not only X, but also Y"`
- Mechanical rule-of-three triads (`"faster, smarter, better"`)
- Staged one-word rhetorical question lines (`"The result?"`, `"The catch?"`, `"Here's why:"`)
- Rocket, fire, lightbulb, sparkle, and dart emoji
- Hashtag walls (keep 0-3 real tags at the bottom only)
- Reflex LinkedIn engagement bait (`"Thoughts?"`, `"Agree?"`, `"Who else?"`, `"Drop a YES"`)
- Uniform sentence lengths or uniform bullet lengths (vary rhythm deliberately)

## Pass 3: Five-Check Humanization Panel (0-100)

Evaluate the cleaned draft across five heuristics (higher = more human):

| Check | What It Measures | Failure Pattern |
|---|---|---|
| **BURSTINESS** | Sentence-length variation across the post | 4+ consecutive sentences of identical length |
| **SPECIFICITY** | Concrete numbers, n8n nodes, Shopify/WooCommerce terms per 100 words | Abstract nouns, vague adjectives, no receipts |
| **SLOP DENSITY** | Hits from `brand/anti-slop.json` per 100 words | Any hard-banned word or stock AI phrase |
| **FINGERPRINT** | Invisible chars, em dashes, curly quotes, uniform formatting | Any em dash or copy-paste watermark |
| **VOICE** | Natural contractions, operator POV, zero structural tells | Stiff prose, staged reveals, guru tone |

- **Scoring rule:** Overall = `0.60 * mean(5 checks) + 0.40 * min(5 checks)`.
- **PASS threshold:** Overall >= 70 AND no single check below 55 AND zero hard-banned clichés.
- **Iteration cap:** If the draft fails after 2 rewrite passes, the underlying angle is formulaic — rewrite from a stronger operational receipt rather than polishing further.

## Pass 4: 3-Question Publish Test

- **Claim it:** Clear, specific Line 1 claim?
- **Show it:** Real workflow mechanism or operational receipt (with missing metrics marked `{{your number}}`)?
- **Aim it:** Directly relevant to Shopify/WooCommerce store owners with one focused close?

## Honest Limits

These five checks are heuristic signals modeled on real writing quality and common machine tells. They are not external AI detectors (GPTZero, Originality, Turnitin) and make no claim of "undetectability". The goal is simple: a Shopify or WooCommerce founder reads the post and immediately hears a real automation engineer.

## Output Format

```text
[Cleaned, copy-ready LinkedIn text]
```

```text
HUMANIZER REPORT (li-human)
removed:       [count] artifacts ([list key swaps/removals])
rewritten:     [list structural tells rewritten]
scores:        BURSTINESS [X] · SPECIFICITY [X] · SLOP [X] · FINGERPRINT [X] · VOICE [X]
overall:       [score] [PASS | REVISE]
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
```
