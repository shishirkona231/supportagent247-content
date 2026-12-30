---
name: yt-edit
platform: youtube
track: track-2
role: video-production
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Turn a timestamped raw recording transcript (SRT, VTT, or Whisper JSON) into
  a precise Edit Decision List (EDL) for Support Agent 247 YouTube videos —
  flagging dead air (preserving natural breath margins), filler cues, verbal
  retakes, and silent n8n/Shopify demo cautions with exact timecodes.
---

# yt-edit (Track 2 — Transcript Edit Decision List)

Turns a raw recording's timestamped transcript into a clean, actionable **Edit Decision List (EDL)** so the editor (human or timeline automation) tightens pacing without making speech sound chopped or robotic.

## Before You Run

1. Require a timestamped transcript (`.srt`, `.vtt`, or Whisper JSON with start/end timestamps). **Never guess or fabricate timecodes.**
2. Default silence floor: **0.40s** (configurable, e.g., `0.35s` for tighter technical tutorials).

## Three Cut Classes to Detect

| Tag | What It Flags | Editing Rule |
|---|---|---|
| **DEAD** | Silence gaps longer than the floor (default >0.40s) | Trim from the **MIDDLE** of the gap, leaving ~0.12-0.15s breath margin on both sides so speech never sounds gasping. |
| **FILLER** | Standalone filler cues (`"um"`, `"uh"`, `"so yeah"`, `"basically"`, `"like, you know"`) | Mark full cue span for removal when it carries zero meaning. |
| **REPEAT** | False starts or restarted sentences | Compare against the previous **actual speech cue** (ignoring intermediate `"um"` cues) and mark the aborted take for removal, keeping the clean retake. |

## Critical Technical-Demo Guardrail (Support Agent 247)

Our videos frequently show silent screen demos (e.g., clicking **Test Workflow** in n8n, waiting 3 seconds for a Shopify webhook response, or watching a Gorgias draft populate).
- **Flag any long silent gap (>= 2.5s) as `CHECK DEMO`** instead of blindly deleting it — a transcript cannot see B-roll or live workflow execution on screen.
- Clearly note in the summary that estimated runtime savings reflect **speech cuts only** and must be verified against visual demos before applying.

## Output Format

```text
EDIT DECISION LIST (EDL)
Source:     [filename / duration]
Floor:      [0.40s]

| # | Type | Cut In | Cut Out | Saved | Context / Note |
|---|---|---|---|---|---|
| 1 | FILLER | 00:08.10 | 00:08.85 | 0.75s | "um, so yeah" |
| 2 | REPEAT | 00:14.20 | 00:18.90 | 4.70s | Restarted Shopify webhook sentence (keep 00:19.10 take) |
| 3 | DEAD | 00:31.25 | 00:32.40 | 1.15s | Trimmed middle; 0.15s breath preserved both sides |
| 4 | CHECK DEMO | 01:12.00 | 01:15.80 | 3.80s | Long silence — verify if n8n execution is animating on screen |

EDL SUMMARY
total-cuts:    [N] ([X] DEAD · [X] FILLER · [X] REPEAT · [X] CHECK DEMO)
speech-saved:  ~[MM:SS] ([X]% of spoken runtime — verify CHECK DEMO gaps visually)
auto-edit:     DISABLED (EDL printed for human/NLE review only)
```
