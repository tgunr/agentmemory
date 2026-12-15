---
type: Fact
title: # what is the kerf size for a xtool P3 M lens?

source: hermes
session_id: local
description: # what is the kerf size for a xtool P3 M lens?

source: hermes
session_id: local-77ef57fa4bb806e41441200289b124273be54a81faaec2a28d61019627f784cd
resource: hermes://session/local-77ef57fa4bb806e414412
resource: agentmemory://memory/mem_mwz0ildt_5185e2e282a4
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Equipment"]
timestamp: 2026-11-27T13:23:47.944Z
source: agentmemory
strength: 7
---
# Content

# what is the kerf size for a xtool P3 M lens?

source: hermes
session_id: local-77ef57fa4bb806e41441200289b124273be54a81faaec2a28d61019627f784cd
resource: hermes://session/local-77ef57fa4bb806e41441200289b124273be54a81faaec2a28d61019627f784cd

# Conversation

- **Session ID:** `local-77ef57fa4bb806e41441200289b124273be54a81faaec2a28d61019627f784cd`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-11-23T21:46:07Z
- **Ended:** 2026-11-25T10:03:55Z
- **Messages:** 14
- **CWD:** `/Volumes/projects/Equipment`
- **Tokens:** 135442 in / 3294 out

---

### 👤 User — 2026-11-23T21:46:08Z

what is the kerf size for a xtool P3 M lens?

### 🤖 Assistant — 2026-11-23T21:46:11Z

<details><summary>Reasoning</summary>

The user is asking about the kerf size for an xTool P3 M lens. This is a factual question about laser engraving/cutting equipment. I should search the web for this information since I don't have it memorized and it's not in my repo or skills.

Let me search for xTool P3 M kerf size lens information.

</details>

**Tool call: web_search**

```json
{
  "query": "xTool P3 M kerf size lens laser cutting",
  "limit": 8
}
```

### 🤖 Assistant — 2026-11-23T21:46:19Z

<details><summary>Reasoning</summary>

The user is asking about the kerf size for an xTool P3 M lens. Based on the search results:

From xTool's official support center:
- M lens: focal length 50.8mm, laser spot 0.2 × 0.2 mm — both engraving and cutting are good

From the DigiKey forum post by someone actually using the P3 with the M lens:
- "The xTool P3 laser has three different lens sizes, and the lens size determines your line width. In our case, we have the Medium size lens, which gives us a line width of 0.20mm."
- "The physical line width is 0.20mm, but I have found that you need to set it to at least 0.22mm to get a tight fit."
- They ended up setting kerf at 0.26mm for their specific scenario (1/8" red mirrored acrylic into 1/4" clear acrylic).

So the kerf/line width for the M lens is approximately 0.20mm (the physical laser spot/line width). In practice, the kerf offset setting needed depends on material — they found 0.22-0.26mm worked for tight fits.

There's no single "kerf size" — kerf depends on material, speed, power, etc. The beam/line width (spot size) for the M lens is 0.2 × 0.2 mm per xTool, and real-world measured cut line width is 0.20mm, with kerf offset settings typically needing to be 0.22mm+ for tight fits.

Let me give a concise, direct answer covering:
1. M lens spot/line width: 0.2 × 0.2 mm (50.8mm focal length)
2. Practical kerf: ~0.20mm physical line width; kerf offset setting typically 0.22–0.26mm depending on material for tight fits
3. Kerf varies by material/speed/power — not a fixed spec

</details>

The xTool P3 M lens doesn't have a single fixed "kerf size" — kerf varies with material, speed, power, and focus — but here are the real numbers:

**Beam/line width (M lens):** xTool lists the M lens at 50.8mm focal length with a 0.2 × 0.2 mm laser spot. A user cutting with the M lens measured the physical cut line width at **0.20 mm**.

**Practical kerf offset:** In xTool Studio's Kerf Offset feature, that same user found they needed to set the kerf to at least **0.22 mm** for a tight fit, and ended up at **0.26 mm** for their specific job (1/8" mirrored acrylic into 1/4" clear acrylic) to get a friction fit without gaps.

So plan on roughly **0.2 mm** as the baseline line width with the M lens, and dial the kerf offset up slightly (0.22–0.26 mm) if you need tight-fitting inlays — test on a scrap of your actual material first, since kerf changes with material thickness and taper.

For reference: S lens = 0.18 × 0.18 mm spot (finer engraving), L lens = 0.23 × 0.23 mm spot (thicker cutting).

### 👤 User — 2026-11-24T21:15:50Z

On an xTool P3, cutting a 3 mm mirrored clear acrylic, what settings and laser should be used?

### 🤖 Assistant — 2026-11-24T21:16:02Z

<details><summary>Reasoning</summary>

The user is asking about cutting 3mm mirrored clear acrylic on an xTool P3. This is a specific material/settings question. Let me search for xTool's recommended settings for this.

</details>

**Tool call: web_search**

```json
{
  "limit": 8,
  "query": "xTool P3 settin
