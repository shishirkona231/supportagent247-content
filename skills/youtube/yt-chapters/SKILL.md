---
name: yt-chapters
platform: youtube
track: track-2
role: video-production
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Generate validated, retention-friendly YouTube timestamps and chapters from
  a timestamped video transcript (SRT, VTT, or Whisper JSON) for Support Agent
  247 walkthroughs — strictly enforcing YouTube's rendering rules and writing
  3-5 word promise-driven chapter titles.
---

# yt-chapters (Track 2 — Validated YouTube Chapters)

Turns a timestamped transcript (`.srt`, `.vtt`, Whisper JSON, or pasted timestamped notes) into crisp YouTube chapters that actually render on the timeline AND act as a retention diagnostic.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Require a real timestamped transcript. **Never invent or guess timestamps.** If no timestamped transcript is provided, stop and request the `.srt` / `.vtt` / Whisper output.

## Non-Negotiable YouTube Rendering Rules

If any single rule fails, YouTube silently ignores the entire block and renders plain text instead of clickable chapters:

1. **First entry MUST be exactly `00:00`** (or `0:00:00` for videos >= 1 hour).
2. **Minimum 3 chapters** total (typical sweet spot: 5-10 chapters for an 8-20 min workflow walkthrough).
3. **Every chapter MUST be at least 10 seconds long** (strictly ascending timestamps).

## Chapter Title Rules (Promise, Not Placeholder)

- **3-5 words per chapter title**, phrased as what the viewer gets in that section in Support Agent 247's plain operator voice:
  - Bad: `Introduction`, `n8n Setup Nodes`, `Conclusion`
  - Good: `The $650 Zapier WISMO Bill`, `Shopify Webhook Trigger Setup`, `Adding the Slack Error Fallback`, `Live Test on Real Order`
- **Retention diagnostic:** If a transcript section cannot be named clearly in 3-5 words, flag it — it is either two sections mashed together or filler that `yt-edit` should cut.
- **Anti-AI-Slop:** Zero banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), zero em dashes (`—`).

## Output Format

```text
COPY-READY YOUTUBE CHAPTERS
00:00 [3-5 word title]
00:42 [3-5 word title]
02:15 [3-5 word title]
...
```

```text
CHAPTERS RECEIPT
count:         [N] chapters (starts at 00:00 · all >=10s · strictly ascending · VALID)
diagnostic:    [Note any bloated or filler section flagged for yt-edit, or "clean pacing"]
anti-slop:     0 banned clichés · 0 em dashes · PASS
```
