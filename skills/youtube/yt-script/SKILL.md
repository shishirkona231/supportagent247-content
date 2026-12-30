---
name: yt-script
platform: youtube
track: track-2
role: video-production
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Write a full YouTube video script for Support Agent 247 from a raw n8n
  workflow or Shopify/WooCommerce automation idea — generating 5 hooks off 21
  proven formulas, keeping the top 2 scored hooks, scripting a zero-fluff
  15-second opener, beat-by-beat spoken copy with [ON SCREEN] canvas cues,
  Anti-AI-Slop filtering, and the 3-Question Publish Test.
---

# yt-script (Track 2 — YouTube Long-Form Video Script)

Turns one concrete Support Agent 247 n8n build, Shopify/WooCommerce bottleneck teardown, or Zapier-migration receipt into a spoken YouTube script engineered to avoid the 0:30 retention cliff.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Read `hooks.json` in this folder (all 21 YouTube hook formulas, shapes, examples, and failure traps).
3. Never invent metrics, client names, or savings. Flag unknown numbers with `{{your number}}` so the host inserts verified receipts before recording.

## The Shape

**The first 15 seconds is the whole job.** It must immediately do three things: confirm the click the title/thumbnail promised, open an operational question the store owner wants answered, and show proof on screen that the working n8n build actually exists.

1. **Hook (0:00 - 0:15):**
   - Draft **5 distinct hook options** from 5 different formulas in `hooks.json`.
   - Score them mentally on Specificity, Click-Confirmation, Stakes, Open Loop, and Spoken Flow (0-100); **present the top 2** with scores and state why the winner fits best.
2. **The Turn (0:15 - 0:45):**
   - State what the viewer is going to see in 1 plain sentence, and start showing the live Shopify/WooCommerce problem or n8n canvas immediately.
   - **Hard bans in the opening 45 seconds:** Zero `"Hey guys, welcome back to the channel"`, zero `"Before we get started"`, zero logo sting, zero `"Make sure to hit subscribe"`. Those cause the 0:30 retention cliff.
3. **The Body (Beat by Beat):**
   - One node, webhook, edge case, or operational step per beat.
   - Mark EVERY single beat with `[ON SCREEN: ...]` (e.g., `[ON SCREEN: n8n canvas zoom on Shopify orders/updated webhook]`, `[ON SCREEN: live JSON payload with fulfillment_status]`). A talking head with nothing visual to look at is a podcast, not a YouTube build walkthrough.
   - Use plain spoken contractions and short sentences the host can say naturally on Take 1.
4. **The Payoff:**
   - Deliver the exact thing the hook promised explicitly and visually (`"That's the full 7-node workflow, and the checklist link is right at the top of the description"`).
5. **The Close:**
   - **One ask only** (e.g., watch the next workflow walkthrough or grab the blueprint at `supportagent247.com`). Never stack three asks.

## Quality Gate

1. **Anti-AI-Slop check (`brand/anti-slop.json`):** Zero banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), zero em dashes (`—`), zero robotic transitions (`"Furthermore"`, `"Without further ado"`).
2. **3-Question Publish Test:**
   - **Claim it:** Does 0:00-0:15 confirm the click with one sharp claim?
   - **Show it:** Does every body beat include concrete `[ON SCREEN]` n8n/Shopify/WooCommerce proof?
   - **Aim it:** Is it built strictly for Shopify/WooCommerce store owners/ops leads with one focused close?

## Output Format

```text
TOP 2 HOOKS (selected from 5 candidates)
1. [Score]/100  #[ID] [Formula]   "[Spoken 0:00-0:15 hook]"
2. [Score]/100  #[ID] [Formula]   "[Spoken 0:00-0:15 hook]"

Winner: #[ID] — [one-sentence reason]
```

```text
FULL SPOKEN SCRIPT (estimated ~[MM:SS] @ 150 WPM)

[0:00-0:15 · HOOK]
[ON SCREEN: ...]
Spoken: "..."

[0:15-0:45 · THE TURN]
[ON SCREEN: ...]
Spoken: "..."

[BEAT 1 · ...]
[ON SCREEN: ...]
Spoken: "..."
...

[PAYOFF + CLOSE]
[ON SCREEN: ...]
Spoken: "..."
```

```text
SCRIPT RECEIPT
runtime:       ~[MM:SS] ([word count] words @ 150 wpm)
hook:          #[ID] [Formula Name]
anti-slop:     0 banned clichés · 0 em dashes · spoken-flow PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
next-steps:    yt-package · yt-seo · yt-chapters (post-record) · yt-shorts
```
