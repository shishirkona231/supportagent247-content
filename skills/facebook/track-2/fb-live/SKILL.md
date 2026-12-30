---
name: fb-live
platform: facebook
track: track-2
role: video-production
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Plan and script a Support Agent 247 Facebook Live technical walkthrough or
  Shopify/WooCommerce n8n teardown — announcement post, timed 20-45 min
  run-of-show, immediate opening 60 seconds, live screen-share demos, single
  close, and replay-clip timestamps, gated by Anti-AI-Slop and the 3-Question
  Publish Test.
---

# fb-live (Track 2 — Facebook Live Walkthrough Run-of-Show)

Plans and scripts live n8n workflow teardowns, Shopify/WooCommerce Q&As, or automation audits on Facebook Live. Fixes the two moments most Lives fail: the first 60 seconds (waiting around for viewers while replay watchers click away) and the last 5 minutes (no clear single ask).

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Confirm the live brief:
   - **Format:** Live n8n build, Shopify/WooCommerce workflow teardown, or store-ops Q&A.
   - **Single Outcome:** One clear action (download workflow checklist at `supportagent247.com`, submit a bottleneck for teardown, or book an ops audit).
   - **Target Length:** 20-45 minutes.
   - **Guest (optional):** Name, store/role, and one operational story.

## Announcement Plan (1-3 Days Before)

Draft with `track-1/fb-post` (Job B):
- Exact topic (one concrete Shopify/WooCommerce workflow we will open live on screen).
- Date, time, and timezone.
- Single action: `"Tap Get reminder"` or `"Drop the workflow bottleneck you want us to debug live."`
- Pair with a day-of `track-1/fb-story` reminder sequence.

## Timed Run-of-Show (Example 30-Min Blueprint)

```text
0:00 - 1:00    OPEN IMMEDIATELY   Start talking at second 1 (replay viewers judge this minute).
                                  State the exact workflow, who it's for (Shopify/WooCommerce),
                                  and the operational receipt we're showing live. Zero waiting.
1:00 - 4:00    THE BOTTLENECK     Show the real before-state (e.g., manual ticket queue, Zapier bill,
                                  webhook failure log).
4:00 - 18:00   LIVE CANVAS WALK   3 timed segments (4-5 min each) showing the live n8n nodes:
                                  - Segment 1: Trigger & Shopify/WooCommerce payload
                                  - Segment 2: AI classification / routing + guardrails
                                  - Segment 3: Error branch, retries & Slack/helpdesk handoff
                                  Insert a clean 10-second verbal reset at each transition so
                                  mid-stream joiners know what's on screen.
18:00 - 25:00  LIVE Q&A           Answer real store-owner questions on screen (human-handled live).
25:00 - 28:00  RECAP + SINGLE ASK Summarize the 3-step blueprint and deliver ONE clear CTA.
28:00 - 30:00  CLEAN CLOSE        End decisively on a complete line (no awkward lingering).
```

## Post-Live Repurposing Plan

Flag 3-5 planned clip windows inside the run-of-show so the replay feeds directly into `fb-repurpose` (Track 2 Reels) and `yt-shorts` after recording.

## Quality Gate

1. Run announcement post and scripted opening 60 seconds through `fb-human` (`brand/anti-slop.json`).
2. Verify the **3-Question Publish Test**: `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
ANNOUNCEMENT POST (via fb-post)
[Humanized copy-ready announcement]

OPENING 60 SECONDS (VERBATIM SPOKEN SCRIPT)
[Zero-wait opening script — ~150 words]

TIMED RUN-OF-SHOW ([20-45] MIN)
[Segment-by-segment table: Timecode | Segment | On-Screen Visual | Key Talking Points | Clip-Worthy Moment]

LIVE RECEIPT
duration:      [X] min
outcome:       [single CTA]
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```
