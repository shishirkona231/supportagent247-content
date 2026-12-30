---
name: pin-create
platform: pinterest
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Plan, write, and QA 3-5 fresh, genuinely distinct 1000x1500 (2:3) Pinterest
  pins for a Support Agent 247 guide, workflow breakdown, or LinkedIn Master
  Draft pointing to supportagent247.com — with search-first titles (keyword in
  first 40 chars, <=100 total), <=800-char descriptions (zero hashtags), <=500-char
  alt text, 3-8 word image headlines, spam/fresh-pin QA checks, Anti-AI-Slop
  filtering, and the 3-Question Publish Test. Strictly excludes auto-posting
  and WoopSocial scheduling.
---

# pin-create (Track 1 — Pinterest Pin Planning, Copy & QA)

Pinterest is a visual search engine, not a chronological social feed. Store owners search for `"Shopify order automation"`, `"WooCommerce n8n workflow"`, or `"Shopify WISMO workflow"` and click through months later. Adapted from `social-media-skills/pinterest-skill` (Steps 1-6: content, design brief, copy, and QA only — all WoopSocial/auto-scheduling steps are intentionally excluded).

## Five Commitments

1. **Different, not duplicated.** Every pin for a `supportagent247.com` URL gets its own angle, visual layout, headline, title, and description — never the same workflow screenshot recolored.
2. **The pin matches its destination page.** Image, title, and description deliver exactly what the target page provides; link is the final canonical URL (UTM params allowed, link shorteners banned).
3. **Keywords, not hashtags.** Lead the title with the search phrase; place natural variants in the description and image headline. Zero hashtags.
4. **Steady spacing, never bursts.** Plan 1 pin/day max per account, space fresh pins for the same URL >= 7 days apart, and assign 1 best-fit board per pin.
5. **Real operational visuals, honest disclosures.** Prefer real n8n canvas captures, architecture diagrams, and checklists over AI art. If an AI-generated image is used, set `"ai": true` and disclose it in the description.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Read the bundled references in `references/`:
   - `references/writing.md` (keyword, title, description, alt text, and headline rules)
   - `references/pinterest-specs.md` (2026 character/media limits, ranking, fresh-pin and spam triggers)
   - `references/plan-schema.md` (portable JSON batch schema for Gemini API / n8n)
3. Inspect the source URL, guide, or LinkedIn Master Draft and extract its real headings, n8n workflow steps, and Shopify/WooCommerce search terms. Never invent search volumes or metrics (`{{your number}}` if missing).

## Step 1: Plan 3-5 Distinct Pin Angles per Destination URL

Choose varied layouts so a batch never reads like one repeated template:

| Angle | Layout | Best For (Support Agent 247) |
|---|---|---|
| Complete architecture diagram | `photo` or `split` | Clean n8n canvas + clear top headline |
| Step-by-step workflow tiles | `grid` (2-8 tiles) | 4-step Shopify/WooCommerce webhook flow or before/after |
| Concrete operational metric | `fact` | Cost/time receipt (e.g., Zapier bill vs. self-hosted n8n) |
| Scannable ops checklist | `list` (3-7 lines) | Error-handling checklist, WISMO triage rules, webhook audit |
| Clean diagram alone | `plain` | Self-explanatory architecture visual strong enough without extra text |

## Step 2: Visual Brief Specs (1000x1500, 2:3)

- **Format:** PNG or JPEG, `1000 x 1500` (2:3), <= 20 MB. Never taller than 1:2.1 (gets cropped in feed).
- **Headline on image:** 3-8 words max, placed near the top, large enough to read cleanly at 236px mobile feed width.
- **Footer:** Small, understated `supportagent247.com` domain mark. Never look like a loud ad.
- **Visual hygiene:** Redact client names, emails, and API keys from any n8n or Shopify screenshots.

## Step 3: Write Copy for Every Pin (`references/writing.md`)

- **Title (<= 100 chars; core keyword in first 40 chars):** Search phrase first, promise second. Unique per pin. No ALL CAPS, no `"AMAZING!!!"`.
- **Description (<= 800 chars; main point in first sentence & within 500 chars):** 1-3 plain sentences explaining what the guide gives, for Shopify/WooCommerce operators, and 1 concrete proof detail. Include main keyword once + 1 close variant once. **Zero hashtags**, zero raw URLs, zero `"link in bio"`.
- **Alt Text (<= 500 chars):** Plain description of what the image shows (including the on-image headline) for screen readers — NOT a copy-paste of the description.
- **Board:** One specific, keyword-named board per pin (e.g., `Shopify Automation Workflows`, `WooCommerce Operations & n8n`, `Ecommerce Customer Support AI`).

## Step 4: Mandatory QA Checklist (Must Pass All)

1. Title <= 100 chars AND primary keyword appears within the first 40 chars.
2. Description <= 800 chars (key point <= 500 chars), 0 hashtags, 0 keyword stuffing.
3. Alt text <= 500 chars and visually descriptive.
4. Zero reused titles, zero reused source visuals for the same destination URL.
5. Canonical final `supportagent247.com` URL (no bit.ly or redirects).
6. Suggested spacing >= 7 days between pins for the same URL (manual human scheduling only).
7. **Anti-AI-Slop check (`brand/anti-slop.json`):** Zero banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), zero em dashes (`—`), zero invisible characters.
8. **3-Question Publish Test:** `Claim it` (clear search promise) · `Show it` (concrete workflow/receipt on pin & destination) · `Aim it` (targeted squarely at Shopify/WooCommerce store owners).

## Output Format

Provide BOTH a readable pin-by-pin summary AND a portable JSON block matching `references/plan-schema.md` (ready for n8n or design rendering). Nothing is uploaded or scheduled automatically.

```text
PINTEREST PIN BATCH · [N] PINS FOR [supportagent247.com/...]

Pin 1 ([id]) — Layout: [list | grid | split | fact | plain]
- Board:        [Exact keyword-named board]
- Visual Brief: [1000x1500 visual instructions]
- On-Image:     [3-8 word headline]
- Title:        [<=100 chars, keyword in first 40] ([X] chars)
- Description:  [1-3 plain sentences, 0 hashtags] ([X] chars)
- Alt Text:     [1-2 descriptive sentences] ([X] chars)
- Link:         [Canonical URL]
- Recommended Gap: Day 1 (manual upload)

...

PIN BATCH RECEIPT
pins:          [N] genuinely distinct designs · 0 duplicate visuals/titles
specs-check:   2:3 (1000x1500) · keyword <=40 chars · 0 hashtags · canonical URLs · PASS
anti-slop:     0 banned clichés · 0 em dashes · PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
auto-post:     DISABLED (human review & manual upload only)
```
