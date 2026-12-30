---
name: fb-repurpose
platform: facebook
track: track-1-and-track-2
role: repurposing
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Repurpose one long Support Agent 247 asset (YouTube video, Facebook Live
  recording, blog guide, or LinkedIn Master Draft) into 5-8 standalone
  Facebook Page pieces across Track 2 (Reels) and Track 1 (Photo posts, Text
  posts, Stories) — strictly excluding Facebook Groups posting and auto-posting.
---

# fb-repurpose (Track 1 & Track 2 — Long Asset to Facebook Page Slate)

Turns one YouTube walkthrough, Facebook Live recording, or LinkedIn Master Draft into 5-8 standalone Facebook Page assets cleanly split between **Track 2 (Reels)** and **Track 1 (Photo, Text, and Story posts)**.

> **Scope guardrail:** Never route extracts to Facebook Groups (`fb-group` is human-only/excluded) and never auto-publish.

## Before You Write

1. Read `brand/voice.md`, `brand/anti-slop.json`, and `../fb-reel/hooks.json`.
2. Read the entire source asset and mine standalone operational moments (numbers, incidents, mistakes, step-by-step n8n builds, quotable lines). Ignore intros and summaries.

## Format Routing Table

| Extracted Moment | Track & Skill | Notes |
|---|---|---|
| Incident story or mistake with a clear arc (<60s) | Track 2 -> `fb-reel` | Re-write a fresh 3-second hook; clip original footage if available |
| Sharp contrarian store-ops claim | Track 1 -> `fb-post` (Job B) | <=150-char mobile fold; links in first comment |
| Step-by-step n8n workflow or before/after | Track 1 -> `fb-photo` (2-5 grid) | Uniform 1080x1350 images + Job A caption |
| Concrete cost/time-saved receipt | Track 2 -> `fb-reel` OR Track 1 -> `fb-post` | Lead with exact number (`{{your number}}` if missing) |
| Behind-the-scenes build log or quick poll | Track 1 -> `fb-story` | Facebook-native stickers only |

## Rules

- **Every piece stands 100% alone.** Never write `"Part 3"` or `"Watch the full video to understand"`.
- **Original Support Agent 247 assets only** (Meta demotes reposted third-party compilations).
- **Rewrite for Facebook; never copy-paste blog paragraphs.**
- Run every drafted piece through `fb-human` and verify the **3-Question Publish Test** (`Claim it`, `Show it`, `Aim it`).

## Output Format

```text
SOURCE: "[Asset Title]" ([duration / word count])
FOUND:  [X] claims · [X] numbers · [X] stories · [X] mechanisms · [X] mistakes

FACEBOOK PAGE REPURPOSE SLATE
| # | Track | Skill | Hook / First Line | Source Timestamp / Anchor |
|---|---|---|---|---|
| 1 | Track 2 | fb-reel | ... | [MM:SS] |
| 2 | Track 1 | fb-photo | ... | [steps 1-4] |
| 3 | Track 1 | fb-post | ... | [claim/number] |
| 4 | Track 1 | fb-story | ... | [behind-the-scenes] |
| 5 | Track 2 | fb-reel | ... | [MM:SS] |

NEXT STEP: Draft selected slots individually through their target skill + fb-human.
```
