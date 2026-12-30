---
name: fb-photo
platform: facebook
track: track-1
role: content-generation
brand_voice: brand/voice.md
anti_slop: brand/anti-slop.json
auto_publish: false
compatible_with: [gemini-api, n8n, claude-code, antigravity]
description: >-
  Plan and write single-photo and multi-photo (2-5 image) Facebook posts for
  Support Agent 247 showing n8n workflow canvases, before/after store ops
  diagrams, and operational receipts — with cover selection, ordering, overlay
  copy, Job A post text, alt text per image, Anti-AI-Slop check, and the
  3-Question Publish Test.
---

# fb-photo (Track 1 — Facebook Photo & Multi-Photo Proof Posts)

Real screenshots of n8n canvases, Shopify/WooCommerce order flows, and before/after dashboards are among Facebook's most shareable business formats. The first image decides whether anyone looks at the rest.

## Before You Write

1. Read `brand/voice.md` and `brand/anti-slop.json`.
2. Choose format based on the asset:
   - **Single photo:** One unmistakable visual receipt (e.g., an anonymized n8n canvas or Zapier vs. n8n cost comparison).
   - **2-5 photo grid:** Best for before/after workflows, 4-step node walkthroughs, or error-handling teardowns. Image 1 displays largest and acts as the hook.

## Cover Image & Multi-Photo Ordering

- **Cover photo = the hook.** Show the finished n8n canvas, live result, or crisp workflow diagram — never a generic stock photo or standalone agency logo.
- **Text overlay (only if needed):** Maximum 6 words, large high-contrast type legible on mobile (Facebook's business-owner audience skews older; avoid tiny 12px UI labels).
- **Recommended 2-5 image sequence:**
  1. **Image 1:** The final outcome or most concrete before/after visual receipt.
  2. **Image 2:** The broken Shopify/WooCommerce bottleneck (before).
  3. **Images 3-4:** The n8n trigger, branching logic, and error-handling nodes.
  4. **Image 5:** Summary architecture checklist or quiet `supportagent247.com` attribution card.

## Export Ratios & Privacy

- **Feed ratio:** `1080 x 1350` (4:5) maximizes mobile screen area; `1080 x 1080` is a safe square fallback. Keep every image in a multi-photo grid the **same aspect ratio** so Facebook doesn't crop awkwardly.
- **Never fabricate or doctor results**, and redact all real client store domains, customer emails, and API keys before exporting.

## Copy & Alt Text

- Write the main post caption using `fb-post` (**Job A** — the photo leads; keep the caption crisp, <=150 chars visible, zero links in body, zero engagement bait).
- Write **1 plain-English alt-text sentence per image** describing what is visible, including any headline text on the image.

## Quality Gate

1. Run caption, overlays, and alt text through `fb-human` rules (`brand/anti-slop.json`).
2. Verify the **3-Question Publish Test**: `Claim it` · `Show it` · `Aim it`.

## Output Format

```text
FACEBOOK PHOTO SET · [N] IMAGE(S) (1080x1350)

Image 1 [COVER]
- Visual:   [what to capture/show, redacted]
- Overlay:  [<=6 words, or none]
- Alt text: [1 plain sentence]

Image 2 ...
```

```text
POST CAPTION (Job A via fb-post)
[Humanized copy-ready Facebook caption]

FIRST COMMENT (optional)
[Link to supportagent247.com workflow guide]
```

```text
PHOTO POST RECEIPT
images:        [N] (uniform ratio · PII redacted)
bait-check:    PASS
anti-slop:     0 banned clichés · 0 em dashes · humanized PASS
publish-test:  Claim it [PASS] · Show it [PASS] · Aim it [PASS]
placeholders:  [none, or list {{your number}}]
```
