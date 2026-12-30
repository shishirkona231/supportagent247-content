---
name: ig-reel
platform: instagram
track: track-2
role: video-production
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write a timed Instagram Reel script (15-45s) for Support Agent 247 using 26
  proven Reel hook formulas, separate on-screen text cards inside the 1080x1920
  safe zone, a beat-by-beat visual sheet, loop-back ending, ig-human anti-slop
  cleanup, and the 3-Question Publish Test.
---

# ig-reel (Track 2 — Instagram Reel Script & Beat Sheet)

Turns one concrete Shopify/WooCommerce automation breakdown or operational receipt into a tight 15-45 second Reel script that store owners actually finish watching.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Read `hooks.json` in this folder (all 26 Reel hook formulas, templates, on-screen versions, and failure traps).
3. Require one specific true operational detail (exact n8n workflow, webhook bug, Zapier bill, or WISMO ticket backlog). Never invent figures; use `{{your number}}` and flag it if unknown.

## The Shape (15-45 Seconds @ ~160-165 WPM)

A Reel is won in the first 2 seconds and retained in the next 5:

```text
0:00 - 0:02   HOOK        The claim. Spoken line + separate on-screen card (<=6 words).
                          Start with visual motion (live n8n canvas zoom, Shopify admin log, or movement).
0:02 - 0:07   THE STAKE   Why this costs a Shopify/WooCommerce store money or hours. One spoken line.
0:07 - ...    THE BODY    One concrete step/receipt per beat (each beat <= 4 seconds).
                          Change frame/visual every beat (canvas zoom -> node config -> live output).
LAST 3s       THE PAYOFF  Deliver exactly what the hook promised + ONE single ask.
LAST LINE     THE LOOP    Echo a word or rhythm from 0:00 so replay loops cleanly.
```

- **Cut every intro.** Zero `"Hey guys"`, zero `"In this video"`, zero logo sting. Start at what would normally be second 6.
- **One idea per Reel.** Two workflows = two Reels.

## On-Screen Text Is a Separate Script

Most viewers scroll muted first. Write on-screen cards separately from spoken lines:
- **6 words or fewer per card.**
- **Hook card appears at Frame 1** (0:00, no silent delay).
- **1080x1920 Safe Zone:** Nothing above `y=230`, nothing below `y=1440`, keep right `230px` clear of the action rail.
- **Burn in clean captions** for the spoken body.

## The Loop

1. **Generate 3 distinct hook options** from 3 different formulas in `hooks.json` — each with BOTH a **Spoken Line** and an **On-Screen Card (<=6 words)**. Rank them on Specificity, Stakes, Brevity (<=3s), and Curiosities/Clarity; pick the winner and state why in 1 sentence.
2. **Write the spoken script** at ~165 wpm (40-125 words for 15-45s), one beat per line, natural contractions, zero rehearsal-heavy clauses.
3. **Audit beat pacing:** Flag and split any hook > 3s, any beat > 4s, or any 3 consecutive beats lacking a concrete visual or operational detail.
4. **Humanize (`ig-human` pass):** Strip all banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), em dashes, and `"stop scrolling"` slop.
5. **Verify the 3-Question Publish Test:** `Claim it` · `Show it` · `Aim it`.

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
0:00-0:02  [HOOK]    Visual: [n8n canvas / Shopify receipt]
                     On-screen: [<=6 WORDS]
                     Spoken: "..."

0:02-0:06  [STAKE]   Visual: [cut / zoom]
                     On-screen: [<=6 WORDS]
                     Spoken: "..."

...

0:25-0:29  [PAYOFF + LOOP]
                     Visual: [final workflow output]
                     On-screen: [<=6 WORDS]
                     Spoken: "..."
```

```text
REEL RECEIPT
hook:          #[ID] [Formula Name]
runtime:       ~[X]s ([word count] words @ 165 wpm · [N] beats)
on-screen:     [N] cards (all <=6 words · inside 1080x1920 safe zone)
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
next-step:     Run track-1/ig-caption (Job A) for accompanying caption
placeholders:  [none, or list {{your number}}]
```
