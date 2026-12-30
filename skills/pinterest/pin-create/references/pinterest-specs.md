# Pinterest Specs, Limits & Discovery Rules

Reference baseline extracted from `social-media-skills/pinterest-skill` (checked November 2026 against Pinterest API v5.28 and Pinterest business product specs). Stricter thresholds apply whenever sources differ.

## Text Limits

| Field | Hard Limit | Display / Working Guidance |
|---|---|---|
| **Title** | 100 characters | First ~40 characters show in home/search feeds — place primary keyword there |
| **Description** | 800 characters | Put the core takeaway in sentence 1 and within the first 500 characters |
| **Alt text** | 500 characters | Required for image pins; descriptive, not a duplicate description |
| **Destination Link** | 2,048 characters | Canonical final URL only (UTM tags allowed; link shorteners banned) |
| **Hashtags** | 0 recommended | Not clickable since ~2020; use natural search phrases instead |

## Media Specs

| Type | Rules |
|---|---|
| **Image Pin** | PNG or JPEG, <= 20 MB, **2:3 recommended (`1000 x 1500`)**; taller than ~1:2.1 gets truncated in feed |
| **Video Pin** | MP4, MOV, or M4V (H.264/H.265), 4s to 15 min (6-15s sweet spot), <= 2 GB, >= 720p, aspect 2:3 / 9:16 / 4:5 / 1:1 |

## How Pins Rank & Distribute

- Relevance + engagement across pin title, pin description, board title/description, destination URL, and visual content — all must align with the landing page.
- Boards work best when specific, keyword-named, and holding 20-100 cohesive pins.
- Top-placed readable text overlay, clean real visual (not overly ad-like), and subtle brand attribution (`supportagent247.com`).
- Seasonal/campaign content (e.g., BFCM / Q4 Shopify prep) should be published **45-90 days ahead** of peak search.

## Fresh Pins, Pacing & Spam Triggers

- **Fresh pins:** Every new pin for a URL must use a fresh image/design and fresh copy. Re-uploading identical images risks spam suppression.
- **Spacing:** Space multiple pins for the same `supportagent247.com` URL **at least 7 days apart**, targeting ~1 fresh pin/day per account (never bursts > 5/day).
- **Spam flags to avoid:** Sudden posting bursts, sending one URL to multiple boards in a short window, duplicate images, deceptive redirects or link shorteners, and unauthorized auto-posting bots.

## Measurement & AI Image Disclosures

- **Judge late:** Pins compound slowly; evaluate performance only after **30-90 days** (outbound clicks to `supportagent247.com` first, saves second). Requires a claimed website on a Pinterest Business account.
- **AI images:** Pinterest labels AI-generated media via metadata and classifiers. Prefer real n8n diagrams/screenshots; when AI imagery is used, set `"ai": true` in the plan JSON and disclose it transparently in the description.
