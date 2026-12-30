---
name: ig-repurpose
platform: instagram
track: track-1-and-track-2
role: repurposing
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Repurpose one long Support Agent 247 asset (YouTube video transcript, n8n
  walkthrough, podcast, client call notes, or LinkedIn Master Draft) into a
  week of standalone Instagram Reels (Track 2), Carousels (Track 1), and Story
  frames (Track 1) without summarizing.
---

# ig-repurpose (Track 1 & Track 2 — Long Asset to Instagram Slate)

Mines one YouTube walkthrough, recorded Loom/canvas demo, or LinkedIn Master Draft into 4-6 standalone Instagram assets split cleanly across **Track 2 (Reels)** and **Track 1 (Carousels & Stories)**.

## Before You Write

1. Read `brand/voice.md`, `brand/anti-slop.json`, and `../ig-reel/hooks.json`.
2. Read the entire source before extracting. Never fabricate facts or metrics (`{{your number}}` if missing).

## Step 1: Extract, Do Not Summarize

Pull standalone operational nuggets into six buckets:
- **Claims** (arguable automation truths)
- **Numbers** (Zapier bills, ticket deflection counts, sync times, hours saved)
- **Stories** (specific Shopify/WooCommerce incident + cost + fix)
- **Mechanisms** (step-by-step n8n node logic)
- **Mistakes** (broken webhooks, missing error branches, prompt bugs)
- **Quotable Lines** (crisp standalone sentences)

Report exact counts found. If fewer than 4 solid extracts exist, flag the source as thin instead of padding.

## Step 2: Route Each Extract to the Right Track & Format

| Extract Type | Target Track & Skill | Why |
|---|---|---|
| **Claim, mistake, or incident story** | Track 2 -> `ig-reel` | Needs voice, face/screen demo, and 2-second spoken hook |
| **Multi-step n8n mechanism or checklist** | Track 1 -> `ig-carousel` | Store owners need to swipe, re-read, and screenshot |
| **Single sharp line or behind-the-scenes log** | Track 1 -> `ig-story` | High-trust follower depth, not feed fluff |

## Step 3: Build the Standalone Slate

- **Every piece stands 100% alone.** Never say `"As I showed in my full YouTube video..."`.
- **Use original footage when repurposing YouTube video:** Note the exact source timecode where the speaker says the line (cut on the sentence, not the breath) AND write a fresh 2-second spoken + on-screen hook.
- **Vary hook formulas** across `../ig-reel/hooks.json` so the week never feels templated.
- **Sequence:** Strongest contrarian Reel first -> mechanism Carousel midweek -> incident/mistake Reel -> operational receipt Reel last.
- Pre-verify every slot passes the **3-Question Publish Test** (`Claim it`, `Show it`, `Aim it`).

## Output Format

```text
SOURCE: "[Asset Title]" ([duration / word count])
FOUND:  [X] claims · [X] numbers · [X] stories · [X] mechanisms · [X] mistakes · [X] lines

INSTAGRAM REPURPOSE SLATE
TUE  [Track 2] ig-reel      #[ID] [Formula]   "[2s spoken hook]" | On-screen: [<=6 WORDS]
                                              Source clip: [MM:SS-MM:SS if video]
WED  [Track 1] ig-carousel  8 slides          Cover: "[<=6-word headline]" (Job B caption)
THU  [Track 1] ig-story     5 frames          Behind-the-scenes receipt + Frame 4 Poll
FRI  [Track 2] ig-reel      #[ID] [Formula]   "[2s spoken hook]" | On-screen: [<=6 WORDS]
SUN  [Track 2] ig-reel      #[ID] [Formula]   "[2s spoken hook]" | On-screen: [<=6 WORDS]

NEXT STEP: Pass each selected slot to ig-reel / ig-carousel / ig-story + ig-human.
```
