---
name: yt-shorts
platform: youtube
track: track-2
role: repurposing
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Extract and script self-contained 20-55 second YouTube Shorts from a long
  Support Agent 247 video transcript — ranking top 5 standalone moments with
  exact timecodes, writing fresh 2-second spoken hooks, separate on-screen
  cards, loop points, 16:9-to-9:16 crop notes, Anti-AI-Slop check, and the
  3-Question Publish Test.
---

# yt-shorts (Track 2 — Long Video to Standalone YouTube Shorts)

A YouTube Short cut from a long n8n walkthrough is NOT just "a good moment". It is a 20-55 second span that **survives completely without the surrounding 15-minute video**.

## Before You Write

1. Read `brand/voice.md`, `brand/anti-slop.json`, and `../yt-script/hooks.json`.
2. Require a timestamped transcript of the long video. Never guess timestamps or fabricate numbers (`{{your number}}` if missing).

## Step 1: Pick the Top 5 Standalone Spans (20-55 Seconds)

Scan the transcript and select ONLY spans where all three are true:
1. **Opens on a complete thought** (zero dependency on the previous 2 minutes).
2. **Contains a clear operational turn** — a Shopify/WooCommerce claim, followed by the exact n8n node, cost receipt, or edge case that proves or complicates it.
3. **Ends on a crisp line**, not a rambling trail-off.

Rank the **Top 5 candidates** with exact `MM:SS-MM:SS` timecodes, runtime, and original first line so the editor can approve or cut any candidate in seconds.

## Step 2: Script Each Selected Short

For each approved Short (or top 2-3 in automated batch mode), produce:
- **A FRESH First Line (0:00 - 0:02):** Long-video openers assume prior context. Write a punchy standalone replacement hook (using `../yt-script/hooks.json`) that can be recorded as a 2-second cold intro or text-over-clip opener.
- **Separate On-Screen Text (First 2s):** <= 6 words, **different words** from the spoken line, sized inside the 9:16 safe zone.
- **Tightened Spoken Cut:** Trim verbal filler while keeping the authentic moment intact.
- **Loop Point:** How the final spoken sentence flows back into the opening hook on replay.
- **16:9 -> 9:16 Vertical Framing Note:** Explicitly call out what gets cropped from the horizontal n8n canvas or Shopify screen recording (e.g., `"Zoom 160% onto nodes 3-5; crop left sidebar; place talking-head inset at top 30%"`).

## Quality Gate

- **Anti-AI-Slop (`brand/anti-slop.json`):** Zero banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), zero em dashes (`—`), zero `"watch the full video to learn more"` crutch endings.
- **3-Question Publish Test:** `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
TOP 5 SHORT CANDIDATES
1. [MM:SS-MM:SS] ([X]s)  "[Original first line]" — Turn: [what proves it]
2. ...

--- SHORT #1 SCRIPT ---
Timecode:       [MM:SS-MM:SS] (~[X]s)
New 0:00 Hook:  "[Fresh spoken opener]" (#[ID] [Formula])
On-Screen (2s): [<=6 WORDS — distinct from spoken hook]
Trimmed Script: [Clean spoken cut]
Loop Point:     [How last line echoes hook]
9:16 Crop Note: [Exact vertical framing instructions for n8n/Shopify screen]

SHORTS RECEIPT
candidates:    5 ranked · [N] scripted
anti-slop:     0 banned clichés · 0 em dashes · PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
```
