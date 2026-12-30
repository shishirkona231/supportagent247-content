---
name: fb-reel
platform: facebook
track: track-2
role: video-production
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write a timed Facebook Reel script for Support Agent 247 off 24 proven hook
  formulas, separate on-screen text cards sized for Facebook's 1080x1920 safe
  zone and 45+ business-owner readability, zero engagement bait, fb-human
  anti-slop pass, and the 3-Question Publish Test.
---

# fb-reel (Track 2 — Facebook Reel Script & Beat Sheet)

Every new video uploaded to Facebook is distributed as a Reel, and the first 3 seconds decide whether a store owner stops scrolling. Writes spoken, plain-English workflow walkthroughs calibrated for Facebook's slightly older, pragmatic business-owner audience.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Read `hooks.json` in this folder (all 24 Facebook Reel hook formulas + dealbreakers).
3. Ground the script in one specific Shopify/WooCommerce operational receipt or n8n build (never fabricate metrics; mark unknown figures `{{your number}}`).

## The Shape

- **Reach clips:** 15-30 seconds (~40-80 words @ 155-165 wpm).
- **Mini-tutorials / workflow walkthroughs:** 45-90 seconds only when every 3-4 second beat earns the next.

```text
0:00 - 0:03   HOOK        Spoken claim + separate on-screen card (<=6 words). Visual motion at Frame 1.
0:03 - 0:08   THE STAKE   Why this costs a Shopify/WooCommerce store money or hours. One plain sentence.
0:08 - ...    THE BODY    One n8n node, trigger, or receipt per beat (each beat <= 4 seconds).
LAST 3s       THE PAYOFF  Deliver the exact promise + ONE single ask.
LAST LINE     THE LOOP    Echo one anchor word from 0:00 so replay lands cleanly.
```

## On-Screen Text & Readability Rules (1080x1920)

- **6 words or fewer per card**, up at Frame 1.
- **Facebook safe zone:** Keep all text out of the **top 250px**, **bottom 400px**, and clear of the **right-hand action rail**.
- **Design for practical store owners (including 45+ viewers):** Larger high-contrast type, slightly cleaner visual pacing than frenetic TikTok edits, burned-in captions (most Facebook video starts muted).

## Non-Negotiable Platform Rules

- **Original footage/voice only.** Meta cuts reach for reposted third-party clips.
- **Zero engagement bait** (dealbreaker): Never script `"like if"`, `"share before this gets deleted"`, `"tag a friend"`, or `"type YES"`.
- **Cut every intro.** Zero greetings, zero `"in this video"`, zero logo stings.
- **Humanize (`fb-human` pass):** Zero banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), zero em dashes.
- **Verify the 3-Question Publish Test:** `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
HOOK OPTIONS
1. #[ID] [Formula]   Spoken:    "[Hook spoken line]"
                     On-screen: [<=6 WORDS]
2. #[ID] [Formula]   Spoken:    "[Hook spoken line]"
                     On-screen: [<=6 WORDS]
3. #[ID] [Formula]   Spoken:    "[Hook spoken line]"
                     On-screen: [<=6 WORDS]

Shooting #[ID]: [one-sentence reason]
```

```text
SPOKEN SCRIPT + TIMED BEAT SHEET
0:00-0:03  [HOOK]    Visual: [n8n canvas / Shopify dashboard]
                     On-screen: [<=6 WORDS]
                     Spoken: "..."
...
```

```text
FB REEL RECEIPT
hook:          #[ID] [Formula Name]
runtime:       ~[X]s ([word count] words @ 160 wpm · [N] beats)
on-screen:     [N] cards (<=6 words · inside FB safe zone)
bait-check:    PASS (0 engagement bait)
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
next-step:     Run track-1/fb-post (Job A) for accompanying Reel caption
placeholders:  [none, or list {{your number}}]
```
