# supportagent247-content

Portable multi-platform content skill repository for **Support Agent 247** (`supportagent247.com`) — **AI Automation & n8n Workflows for Shopify and WooCommerce Store Owners**.

Built by auditing 6 upstream agent-skill repositories (63 `SKILL.md` files total), extracting all **28 workflow-compatible skills**, adapting every framework to our **"Show, Don't Sell"** brand voice, enforcing strict **Anti-AI-Slop** rules and the **3-Question Publish Test**, and stripping out all human-only engagement and auto-posting modules.

---

## Core Brand Guardrails (`brand/voice.md` & `brand/anti-slop.json`)

- **Niche & ICP:** Shopify and WooCommerce store owners and ops leads ($500K-$20M/yr) dealing with WISMO tickets, Zapier task bills, broken 3PL/ERP syncs, and repetitive support workflows.
- **Core Strategy — "Show, Don't Sell":** Every piece leads with real n8n workflow breakdowns, concrete store-ops pain points, and verifiable operational receipts (never vague AI hype or fabricated metrics; unknown figures are flagged with `{{your number}}`).
- **Strict Anti-AI-Slop Rules:** Zero tolerance for banned clichés (`leverage`, `unlock`, `game changer`, `dive deep`, `delve`, `tapestry`), zero em dashes (`—`), zero invisible Unicode watermarks, and zero engagement bait (`Thoughts?`, `Agree?`, `Tag a friend`, `Type YES`).
- **3-Question Publish Test (Mandatory Gate on Every Draft):**
  1. **Claim it:** Does Line 1 / the opening 2-3 seconds make one sharp, specific, falsifiable claim?
  2. **Show it:** Does the body prove it with an n8n mechanism, webhook/node sequence, or operational receipt?
  3. **Aim it:** Is it aimed squarely at Shopify/WooCommerce store owners with one clear, low-friction close?
- **Human-in-the-Loop Only (`auto_publish: false`):** No auto-posting, no scheduling bots, no automated comments/replies/DMs/Messenger/Groups posting.

---

## Two-Track Content Pipeline

### Track 1 — Text & Image Engine (LinkedIn Master Draft -> Multi-Platform)
1. **Master Draft:** Start in `skills/linkedin/li-post` (or `li-repurpose` from a transcript/build log) and pass through `li-human`.
2. **Distribute & Adapt:**
   - **LinkedIn:** `li-carousel` (8-12 slide PDF workflow walkthroughs)
   - **X (Twitter):** `x-post`, `x-thread`, `x-repurpose`, `x-human`
   - **Instagram (Track 1):** `ig-carousel`, `ig-caption`, `ig-story`, `ig-human`
   - **Facebook (Track 1):** `fb-post`, `fb-photo`, `fb-story`, `fb-human`
   - **Pinterest (Track 1):** `pin-create` (3-5 distinct 1000x1500 search pins per `supportagent247.com` URL)

### Track 2 — Dedicated Video Engine (YouTube -> Shorts & Reels)
1. **Long-Form YouTube:** `yt-script` -> record -> `yt-edit` (EDL) -> `yt-chapters` -> `yt-package` (title + <=3-word thumbnail) -> `yt-seo`.
2. **Short-Form Video Distribution:**
   - **YouTube Shorts:** `yt-shorts` (extract & re-hook standalone 20-55s spans)
   - **Instagram Reels:** `ig-reel`, `ig-repurpose` (+ `ig-caption` Job A & `ig-human`)
   - **Facebook Reels & Live:** `fb-reel`, `fb-repurpose`, `fb-live` (+ `fb-post` Job A & `fb-human`)

---

## Portability Across Gemini API, n8n, Claude Code & Antigravity

Every `SKILL.md` file uses clean Markdown + standard YAML frontmatter (`name`, `platform`, `track`, `role`, `brand_voice`, `anti_slop`, `auto_publish`, `compatible_with`) and executes cleanly without local shell script dependencies:

- **Gemini API:** Concatenate `brand/voice.md` + the target `SKILL.md` (and `hooks.json` / `brand/anti-slop.json` if needed) into `system_instruction`.
- **n8n:** Read `brand/voice.md` and target `SKILL.md` from Git/disk inside a **Read Binary File / GitHub** node and pass them into your **Gemini / LLM Chain** or **AI Agent** node.
- **Claude Code & Antigravity:** Open this repo as a workspace or point skill discovery to `skills/`; invoke any skill directly by name (e.g., `li-post`, `x-thread`, `ig-reel`, `pin-create`, `yt-script`).

---

## Repository Folder Tree

```text
supportagent247-content/
├── README.md
├── AUDIT.md
├── .gitignore
├── brand/
│   ├── voice.md
│   └── anti-slop.json
└── skills/
    ├── linkedin/                        # Track 1 — Master Draft Source
    │   ├── li-post/
    │   │   ├── SKILL.md
    │   │   └── hooks.json               # 21 LinkedIn hook formulas
    │   ├── li-carousel/
    │   │   └── SKILL.md
    │   ├── li-repurpose/
    │   │   └── SKILL.md
    │   └── li-human/
    │       └── SKILL.md
    ├── x/                               # Track 1 — Claims & Workflow Threads
    │   ├── x-post/
    │   │   ├── SKILL.md
    │   │   └── hooks.json               # 21 X hook formulas
    │   ├── x-thread/
    │   │   └── SKILL.md
    │   ├── x-repurpose/
    │   │   └── SKILL.md
    │   └── x-human/
    │       └── SKILL.md
    ├── instagram/                       # Track 1 (Text/Image) & Track 2 (Video/Reels)
    │   ├── track-1/
    │   │   ├── ig-caption/
    │   │   │   └── SKILL.md
    │   │   ├── ig-carousel/
    │   │   │   └── SKILL.md
    │   │   ├── ig-story/
    │   │   │   └── SKILL.md
    │   │   └── ig-human/
    │   │       └── SKILL.md
    │   └── track-2/
    │       ├── ig-reel/
    │       │   ├── SKILL.md
    │       │   └── hooks.json           # 26 Instagram Reel hook formulas
    │       └── ig-repurpose/
    │           └── SKILL.md             # Outputs Track 2 Reels + Track 1 Carousels/Stories
    ├── facebook/                        # Track 1 (Text/Image) & Track 2 (Video/Reels/Live)
    │   ├── track-1/
    │   │   ├── fb-post/
    │   │   │   └── SKILL.md
    │   │   ├── fb-photo/
    │   │   │   └── SKILL.md
    │   │   ├── fb-story/
    │   │   │   └── SKILL.md
    │   │   └── fb-human/
    │   │       └── SKILL.md
    │   └── track-2/
    │       ├── fb-reel/
    │       │   ├── SKILL.md
    │       │   └── hooks.json           # 24 Facebook Reel hook formulas
    │       ├── fb-repurpose/
    │       │   └── SKILL.md             # Outputs Track 2 Reels + Track 1 Photo/Text (no Groups)
    │       └── fb-live/
    │           └── SKILL.md
    ├── pinterest/                       # Track 1 — Search-Driven Visual Pins (No Auto-Posting)
    │   └── pin-create/
    │       ├── SKILL.md
    │       └── references/
    │           ├── writing.md
    │           ├── pinterest-specs.md
    │           └── plan-schema.md
    └── youtube/                         # Track 2 — Dedicated Video Engine
        ├── yt-script/
        │   ├── SKILL.md
        │   └── hooks.json               # 21 YouTube hook formulas
        ├── yt-package/
        │   └── SKILL.md
        ├── yt-seo/
        │   └── SKILL.md
        ├── yt-chapters/
        │   └── SKILL.md
        ├── yt-shorts/
        │   └── SKILL.md
        └── yt-edit/
            └── SKILL.md
```

---

## Upstream Attribution

Frameworks extracted, audited, and adapted for Support Agent 247 from:
- LinkedIn: [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)
- X (Twitter): [Jakeschincariol/x-agent-skill](https://github.com/Jakeschincariol/x-agent-skill)
- Instagram: [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)
- Facebook: [ramkesh430/facebook-agent-skill](https://github.com/ramkesh430/facebook-agent-skill)
- YouTube: [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill)
- Pinterest: [social-media-skills/pinterest-skill](https://skillmd.com/skills/social-media-skills/pinterest-skill) (auto-posting/WoopSocial removed)

See [AUDIT.md](./AUDIT.md) for the complete 63-skill source breakdown.
