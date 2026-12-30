---
name: x-thread
platform: x
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Build a multi-post X thread (5-12 posts) breaking down an n8n workflow,
  Shopify/WooCommerce automation architecture, or step-by-step ops teardown for
  Support Agent 247, respecting X weighted character counts, stripping thread
  boilerplate, and gating output with the 3-Question Publish Test.
---

# x-thread (Track 1 — X Workflow Thread)

Most readers drop off after Post 1, so an X thread is really one strong standalone post with a sequential payoff. Use `x-thread` ONLY for steps, lists, node-by-node n8n architectures, or multi-beat incident stories. If the input is a single claim, route it to `x-post`.

## Before You Write

1. Read `brand/voice.md`, `brand/anti-slop.json`, and `../x-post/hooks.json`.
2. Decide format before drafting and state why:
   - Single claim -> `x-post`
   - One narrative argument with no natural steps -> Premium long post (`x-post`)
   - Sequential n8n nodes, checklist, or multi-beat operational teardown -> `x-thread`

## Thread Structure (5-12 Posts)

Under 3 posts should be a single post; over 12 posts loses completion fast.

```text
Post 1     THE HOOK     Stands 100% alone. Names the exact workflow/outcome and stakes.
                        Best formulas: #16 Thread Promise, #2 Number Reveal, #5 The List.
Post 2     THE STAKE    Why this Shopify/WooCommerce problem leaks time/money + operational proof.
Posts 3-N  ONE IDEA/POST One n8n node, trigger, branch, or rule per post.
                        1 line of claim + 1-2 lines of exact mechanism.
Post N+1   THE RECAP    The whole workflow as a tight scannable list (built to be bookmarked/screenshotted).
Last Post  THE ASK      One action only (follow, bookmark, or link to supportagent247.com).
```

## Rules

- **Post 1 does 80% of the work.** Under ~240 weighted chars; concrete number or workflow name upfront.
- **NEVER write `"A thread 🧵"` or `"1/ Here's a thread"` as the hook.** X's UI already shows it is a thread; spend every character on the payoff.
- **Every post must fit <= 280 weighted characters** (URLs = 23, emoji = 2) with zero awkward mid-sentence splits.
- **Every middle post must survive alone** in someone's timeline without needing Post 1 for basic sense.
- **Links go in the LAST post only** (a link in Post 2 sends readers off X before the payoff).
- **Zero thread boilerplate:** Never write `"If you found this thread helpful, please repost post 1 and follow me for more!"`.
- **Humanize every single post** via `x-human` rules (`brand/anti-slop.json`): zero banned clichés, zero em dashes, zero invisible characters.
- **Run the 3-Question Publish Test** (`Claim it`, `Show it`, `Aim it`) across the thread as a whole.

## Output Format

```text
THREAD · [N] POSTS

--- Post 1 ([X]/280) ---
[Hook post text]

--- Post 2 ([X]/280) ---
[Stake + proof text]

...

--- Post [N-1] ([X]/280) ---
[Standalone recap list]

--- Post [N] ([X]/280) ---
[Single operator ask / optional supportagent247.com link]
```

```text
THREAD RECEIPT
posts:         [N] (all <=280 weighted chars · 0 mid-sentence splits)
hook:          #[ID] [Formula Name]
links:         last post only (or none)
anti-slop:     0 banned clichés · 0 thread boilerplate · 0 em dashes · PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```

Nothing is posted automatically.
