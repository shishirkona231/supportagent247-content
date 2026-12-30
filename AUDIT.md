# Full 6-Source Agent Skill Audit — Support Agent 247

Complete inventory and classification of every `SKILL.md`, prompt template, reference document, and automation module across all 6 upstream sources.

## Summary Counts

| Source | Repository / URL | `SKILL.md` Files | Track 1 (Text/Image) | Track 2 (Video/Reels/YT) | On-Demand | Human-Only / Excluded | Supporting Prompt/Ref/Auto Files |
|---|---|---:|---:|---:|---:|---:|---|
| **LinkedIn** | `Jakeschincariol/linkedin-agent-skill` | **11** | 4 | 0 | 3 | 4 | `templates/voice.md` |
| **X (Twitter)** | `Jakeschincariol/x-agent-skill` | **11** | 4 | 0 | 4 | 3 | `templates/voice.md` |
| **Instagram** | `Jakeschincariol/instagram-agent-skill` | **13** | 4 (+1 shared) | 1 (+1 shared) | 4 | 3 | `templates/voice.md` |
| **Facebook** | `ramkesh430/facebook-agent-skill` | **16** | 4 (+1 shared) | 2 (+1 shared) | 5 | 4 (+auto) | `templates/voice.md`, `templates/ideas.md`, `automation/*` |
| **YouTube** | `Jakeschincariol/youtube-agent-skill` | **11** | 0 | 6 | 4 | 1 | `templates/voice.md` |
| **Pinterest** | `social-media-skills/pinterest-skill` (via `skillmd.com`) | **1** | 1 (Steps 1-6) | 0 | 0 | (Steps 0,7-9) | `references/{writing,pinterest-specs,plan-json,woopsocial}.md` |
| **TOTAL** | **6 Sources** | **63** | **17 + 2 shared** | **9 + 2 shared** | **20** | **15 (+2 auto modules)** | **28 unique workflow-compatible skills adapted into `skills/`** |

> Note: `ig-repurpose` and `fb-repurpose` span both Track 1 (carousels/photo/text) and Track 2 (Reels), so total unique workflow-compatible `SKILL.md` files = `4 + 4 + 6 + 7 + 6 + 1 = 28` (`28 + 20 + 15 = 63`).

---

## 1. Workflow-Compatible Skills (Included & Adapted in `skills/`)

### Track 1 — Text & Image Pipeline (LinkedIn Master Draft -> X, IG, FB, Pinterest)

| Source | Original Filename | Adapted Path | Function |
|---|---|---|---|
| LinkedIn | `skills/li-post/SKILL.md` (+ `hooks.json`) | `skills/linkedin/li-post/SKILL.md` | **Master Draft Source** — LinkedIn post + 21 hook formulas |
| LinkedIn | `skills/li-carousel/SKILL.md` | `skills/linkedin/li-carousel/SKILL.md` | LinkedIn PDF document carousel (8-12 slides, 1080x1350) |
| LinkedIn | `skills/li-repurpose/SKILL.md` | `skills/linkedin/li-repurpose/SKILL.md` | Extract 4-6 standalone LinkedIn Master Drafts from long assets |
| LinkedIn | `skills/li-human/SKILL.md` (+ `slop.json`) | `skills/linkedin/li-human/SKILL.md` | Anti-AI-Slop cleaner & 5-check humanizer |
| X | `skills/x-post/SKILL.md` (+ `hooks.json`) | `skills/x/x-post/SKILL.md` | Single X post (<=280 weighted chars) + 21 hook formulas |
| X | `skills/x-thread/SKILL.md` | `skills/x/x-thread/SKILL.md` | Multi-post X workflow thread (5-12 posts) |
| X | `skills/x-repurpose/SKILL.md` | `skills/x/x-repurpose/SKILL.md` | Repurpose Master Draft / long asset into 5-8 X posts + 1 thread |
| X | `skills/x-human/SKILL.md` (+ `slop.json`) | `skills/x/x-human/SKILL.md` | Anti-AI-Slop & X thread-boilerplate stripper |
| Instagram | `skills/ig-caption/SKILL.md` | `skills/instagram/track-1/ig-caption/SKILL.md` | Instagram caption (125-char fold, keywords, <=5 hashtags, alt text) |
| Instagram | `skills/ig-carousel/SKILL.md` | `skills/instagram/track-1/ig-carousel/SKILL.md` | Instagram carousel (6-10 slides, 1080x1350, standalone Slide 2) |
| Instagram | `skills/ig-story/SKILL.md` | `skills/instagram/track-1/ig-story/SKILL.md` | Daily 3-7 frame Story sequence + Frame 4 sticker placement |
| Instagram | `skills/ig-human/SKILL.md` (+ `slop.json`) | `skills/instagram/track-1/ig-human/SKILL.md` | Anti-AI-Slop cleaner for IG captions, carousels, Stories & Reels |
| Facebook | `skills/fb-post/SKILL.md` | `skills/facebook/track-1/fb-post/SKILL.md` | Facebook Page post / Reel caption (150-char fold, anti-bait) |
| Facebook | `skills/fb-photo/SKILL.md` | `skills/facebook/track-1/fb-photo/SKILL.md` | Single & multi-photo (2-5 grid) proof posts + alt text |
| Facebook | `skills/fb-story/SKILL.md` | `skills/facebook/track-1/fb-story/SKILL.md` | Daily 3-7 frame Facebook Story sequence (FB-native stickers) |
| Facebook | `skills/fb-human/SKILL.md` (+ `slop.json`) | `skills/facebook/track-1/fb-human/SKILL.md` | Anti-AI-Slop & Facebook engagement-bait stripper |
| Pinterest | `skills/pinterest-skill/SKILL.md` (Steps 1-6) + `references/{writing,pinterest-specs,plan-json}.md` | `skills/pinterest/pin-create/SKILL.md` + `references/` | 2:3 (1000x1500) pin planning, SEO copy, alt text & QA (WoopSocial auto-posting removed) |

### Track 2 — Video, Reels & YouTube Pipeline

| Source | Original Filename | Adapted Path | Function |
|---|---|---|---|
| Instagram | `skills/ig-reel/SKILL.md` (+ `hooks.json`) | `skills/instagram/track-2/ig-reel/SKILL.md` | 15-45s Reel script, 26 hook formulas, on-screen cards, timed beat sheet |
| Instagram | `skills/ig-repurpose/SKILL.md` *(Track 1 & 2)* | `skills/instagram/track-2/ig-repurpose/SKILL.md` | Repurpose long video/assets into Track 2 Reels + Track 1 Carousels/Stories |
| Facebook | `skills/fb-reel/SKILL.md` (+ `hooks.json`) | `skills/facebook/track-2/fb-reel/SKILL.md` | Facebook Reel script, 24 hook formulas, FB safe zone, anti-bait |
| Facebook | `skills/fb-repurpose/SKILL.md` *(Track 1 & 2)* | `skills/facebook/track-2/fb-repurpose/SKILL.md` | Repurpose long assets into Track 2 Reels + Track 1 Photo/Text/Story (Groups excluded) |
| Facebook | `skills/fb-live/SKILL.md` | `skills/facebook/track-2/fb-live/SKILL.md` | Facebook Live walkthrough run-of-show, opening 60s, replay clip marks |
| YouTube | `skills/yt-script/SKILL.md` (+ `hooks.json`) | `skills/youtube/yt-script/SKILL.md` | Full YouTube spoken script, 21 hook formulas, `[ON SCREEN]` cues |
| YouTube | `skills/yt-package/SKILL.md` | `skills/youtube/yt-package/SKILL.md` | Title + <=3-word thumbnail pairing (40/60-char truncation lint) |
| YouTube | `skills/yt-seo/SKILL.md` | `skills/youtube/yt-seo/SKILL.md` | Search-first description, <=15 disambiguation tags, 3-query test |
| YouTube | `skills/yt-chapters/SKILL.md` | `skills/youtube/yt-chapters/SKILL.md` | Validated `00:00` YouTube chapters from transcript |
| YouTube | `skills/yt-shorts/SKILL.md` | `skills/youtube/yt-shorts/SKILL.md` | Extract & script standalone 20-55s Shorts + 9:16 crop notes |
| YouTube | `skills/yt-edit/SKILL.md` | `skills/youtube/yt-edit/SKILL.md` | Transcript Edit Decision List (DEAD, FILLER, REPEAT, CHECK DEMO) |

---

## 2. On-Demand Skills (20 `SKILL.md` Files — Excluded from Automated Workflows)

| Source | Filename | Category | Purpose |
|---|---|---|---|
| LinkedIn | `skills/li-plan/SKILL.md` | Plan | Weekly LinkedIn calendar & timing plan |
| LinkedIn | `skills/li-audit/SKILL.md` | Audit | Post-mortem analytics review |
| LinkedIn | `skills/li-profile/SKILL.md` (+ `rubric.json`) | Profile | 12-part LinkedIn profile score & rewrite |
| X | `skills/x-plan/SKILL.md` (+ `weights.py`) | Plan | Weekly X posting plan |
| X | `skills/x-audit/SKILL.md` (+ `audit.py`) | Audit | X analytics post-mortem |
| X | `skills/x-profile/SKILL.md` (+ `rubric.json`) | Profile | 12-part X profile score & rewrite |
| X | `skills/x-viral/SKILL.md` (+ `pull.py`, `swipe.py`) | Research | Niche viral post outlier scanner & swipe file |
| Instagram | `skills/ig-plan/SKILL.md` | Plan | Weekly Instagram posting plan |
| Instagram | `skills/ig-audit/SKILL.md` | Audit | Reel/post performance post-mortem |
| Instagram | `skills/ig-profile/SKILL.md` (+ `rubric.json`) | Profile | 12-part IG profile rubric & rewrite |
| Instagram | `skills/ig-viral/SKILL.md` (+ `swipe.py`) | Research | Niche Reels outlier scanner & swipe file |
| Facebook | `skills/fb-plan/SKILL.md` | Plan | Weekly Facebook Page plan |
| Facebook | `skills/fb-audit/SKILL.md` | Audit | Post-mortem outlier review |
| Facebook | `skills/fb-page/SKILL.md` (+ `rubric.json`) | Profile | 14-part Facebook Page rubric & rewrite |
| Facebook | `skills/fb-viral/SKILL.md` (+ `swipe.py`) | Research | Niche Facebook outlier scanner & swipe file |
| Facebook | `skills/fb-boost/SKILL.md` | Paid Ads | Paid boost evaluation & ad copy |
| YouTube | `skills/yt-plan/SKILL.md` | Plan | Weekly/monthly upload schedule planner |
| YouTube | `skills/yt-audit/SKILL.md` | Audit | End-to-end YouTube channel audit |
| YouTube | `skills/yt-retention/SKILL.md` (+ `retention.py`) | Audit | YouTube Studio audience-retention CSV diagnosis |
| YouTube | `skills/yt-viral/SKILL.md` (+ `swipe.py`) | Research | Niche YouTube outlier scanner & swipe file |

---

## 3. Human-Only / Excluded Skills (15 `SKILL.md` Files + Auto-Posting Suites)

| Source | Filename | Exclusion Reason |
|---|---|---|
| LinkedIn | `skills/li-comment/SKILL.md` | Outbound commenting on others' posts |
| LinkedIn | `skills/li-reply/SKILL.md` | Comment replies under own posts |
| LinkedIn | `skills/li-dm/SKILL.md` | Connection notes & DM outreach |
| LinkedIn | `skills/li-inbox/SKILL.md` | Inbox triage & message replies |
| X | `skills/x-comment/SKILL.md` | Outbound replies on others' X posts |
| X | `skills/x-reply/SKILL.md` | Comment replies under own X posts |
| X | `skills/x-dm/SKILL.md` | X DMs & inbox triage |
| Instagram | `skills/ig-comment/SKILL.md` | Outbound comments on others' posts/Reels |
| Instagram | `skills/ig-reply/SKILL.md` | Comment replies under own posts/Reels |
| Instagram | `skills/ig-dm/SKILL.md` | Instagram DMs & keyword delivery |
| Facebook | `skills/fb-comment/SKILL.md` | Outbound comments on Pages/Groups |
| Facebook | `skills/fb-reply/SKILL.md` | Comment replies under own posts |
| Facebook | `skills/fb-dm/SKILL.md` | Facebook Messenger DMs & FAQs |
| Facebook | `skills/fb-group/SKILL.md` | Facebook Groups posting & group management |
| Facebook | `automation/{SETUP.md,generate.py,publish.py,get_page_token.py,workflows/*}` | Auto-posting / scheduling pipeline |
| YouTube | `skills/yt-comment/SKILL.md` | Drafting replies to YouTube comments |
| Pinterest | `skills/pinterest-skill/SKILL.md` (Steps 0, 7-9), `references/woopsocial.md`, `scripts/{schedule.py,upload_parts.py}` | WoopSocial MCP auto-uploading & scheduling |
