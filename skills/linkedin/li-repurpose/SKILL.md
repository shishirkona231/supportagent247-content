---
name: li-repurpose
platform: linkedin
track: track-1
role: repurposing
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Extract 4-6 standalone LinkedIn Master Draft angles from a long Support Agent
  247 asset (YouTube video transcript, workflow teardown, client call notes,
  blog post, or n8n documentation) without summarizing, mapped to varied hook
  formulas from li-post/hooks.json and gated by brand/voice.md.
---

# li-repurpose (Track 1 — Long Asset to LinkedIn Master Drafts)

One solid YouTube walkthrough, workflow build log, or client discovery transcript contains 4-6 standalone LinkedIn posts. Never write a summary of the video; extract the sharpest standalone operational pieces.

## Before You Write

1. Read `brand/voice.md`, `brand/anti-slop.json`, and `../li-post/hooks.json`.
2. Read the entire source asset before extracting anything. Never invent metrics or facts absent from the source.

## Step 1: Extract, Do Not Summarize

Mine the full source asset into six buckets:

| Extract Type | What to Pull | Best LinkedIn Format |
|---|---|---|
| **Claims** | Any strong, arguable ops or automation position | `li-post` (#1 Contrarian, #4 Hot Take) |
| **Numbers** | Exact task costs, hours saved, ticket counts, latency drops | `li-post` (#17 Time Anchor, #2 Number Reveal) |
| **Stories** | Specific store incident: trigger, failure, cost, fix | `li-post` (#9 Cold Open, #3 Mistake) |
| **Mechanisms** | Node-by-node n8n / Shopify / WooCommerce logic | `li-carousel` or `li-post` (#21 Direct Value) |
| **Mistakes** | Broken webhooks, missing error branches, costly Zapier traps | `li-post` (#3 Mistake, #11 Confession) |
| **Quotable Lines** | Crisp operator lines that already hit as-is | `li-post` opener or turn line |

List exact counts found before planning. If the source yields fewer than 4 concrete extracts, state plainly that the source is thin rather than stretching fluff into a week of posts.

## Step 2: Build the Weekly Master Draft Slate

- **Every post must stand 100% alone.** The reader has never seen the YouTube video or blog post. Never write `"In my latest video..."` or `"As I shared on YouTube..."`.
- **Vary hook formulas** across `../li-post/hooks.json` so the week never reads like a template mill.
- **Sequence deliberately:**
  1. Strongest contrarian claim or cost number first.
  2. Operational story / mistake midweek.
  3. Step-by-step n8n mechanism (`li-carousel` or breakdown post) last, when engaged store owners are watching.
- **Pre-screen every planned slot** against the **3-Question Publish Test** (`Claim it`, `Show it`, `Aim it`).

## Output Format

```text
SOURCE: "[Asset Title]" ([duration / word count])
FOUND:  [X] claims · [X] numbers · [X] stories · [X] mechanisms · [X] mistakes · [X] quotable lines

LINKEDIN MASTER DRAFT SLATE
MON  li-post      #[ID] [Formula]   [Proposed Line 1 hook]
                                    Proof anchor: [exact fact/node from source]
WED  li-post      #[ID] [Formula]   [Proposed Line 1 hook]
                                    Proof anchor: [exact fact/node from source]
THU  li-carousel  8-10 slides       [<=6-word cover headline]
                                    Mechanism: [exact workflow steps]
FRI  li-post      #[ID] [Formula]   [Proposed Line 1 hook]
                                    Proof anchor: [exact fact/node from source]

NEXT STEP: Pass any slot into li-post (or li-carousel) + li-human one at a time.
```

In interactive sessions, draft one slot at a time when requested. In automated n8n/Gemini batch runs, emit the structured slate first, then invoke `li-post` + `li-human` per selected slot so each draft maintains distinct rhythm and voice.
