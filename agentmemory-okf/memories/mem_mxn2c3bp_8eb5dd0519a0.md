---
type: Fact
title: # CNC Wood Inlay Toolpath Refresher

source: hermes
session_id: 20260711_063741_
description: # CNC Wood Inlay Toolpath Refresher

source: hermes
session_id: 20260711_063741_ef84c5
resource: hermes://session/20260711_063741_ef84c5

# Conversation

- **Session ID:** `20260711_063741_ef84c5`
- *
resource: agentmemory://memory/mem_mxn2c3bp_8eb5dd0519a0
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:30:39.703Z
source: agentmemory
strength: 7
---
# Content

# CNC Wood Inlay Toolpath Refresher

source: hermes
session_id: 20260711_063741_ef84c5
resource: hermes://session/20260711_063741_ef84c5

# Conversation

- **Session ID:** `20260711_063741_ef84c5`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-07-11T11:37:44Z
- **Ended:** 2026-07-11T11:58:55Z
- **Messages:** 11
- **CWD:** `/Volumes/davec`
- **Tokens:** 30 in / 5635 out
- **Est. cost:** $0.0321

---

### 👤 User — 2026-07-11T11:37:44Z

give me a run down on how to create an inlay onto a piece of stock, I know the basic principles, need refresh on tools and toolpath to put a .250 or .125 inlay of contrasting wood colors.

### 🤖 Assistant — 2026-07-11T11:37:52Z

<details><summary>Reasoning</summary>

The user wants a refresher on creating wood inlays on their CNC. They know the basics but need specifics on tools and toolpaths for .250 or .125 thick contrasting wood inlays. They have a Onefinity Foreman CNC with a 2kW spindle. Let me check the CNC-related skills and memory I have about their setup.

From memory: Onefinity Foreman CNC, Redline controller, 2kW spindle. There's a CNC profile and a "vectric-cam" skill that might be useful. Let me load the relevant skills to give them accurate, shop-specific advice.

Actually, let me check the vectric-cam skill since that's CAM software they likely use (VCarve), and the mcp-router-guide might not be relevant here. 

I'll pull up the vectric-cam skill for CAM-specific guidance and craft a solid answer from my CNC inlay knowledge combined with what they've told me about their setup.

</details>

**Tool call: skill_view**

```json
{
  "name": "vectric-cam"
}
```

### 🤖 Assistant — 2026-07-11T11:37:57Z

<details><summary>Reasoning</summary>

...


</details>

**Tool call: skill_view**

```json
{
  "name": "vectric-cam",
  "file_path": "references/tool-database.md"
}
```

**Tool call: skill_view**

```json
{
  "name": "vectric-cam",
  "file_path": "references/aspire-basics.md"
}
```

### 🤖 Assistant — 2026-07-11T11:38:30Z

<details><summary>Reasoning</summary>

The user wants a refresher on creating inlays (.250 or .125 thick) using their CNC router. They know the basics but need specifics on tools and toolpaths. Let me give them a practical rundown based on what I know about their setup (Onefinity Foreman, 2kW spindle, VCarve/Aspire).

There are two main approaches to inlay:
1. **Flush-trim / inlay ring method** — cut the recess in the stock and the matching piece using a 2D profile pass, then hand-trim the overlay
2. **Dual-cut (master plate) method** — use a specialized inlay tool or a V-bit approach

The most common and cleanest CNC approach for thick inlays (.250/.125) is the **flush-trim bearing** method or the **inlay toolpath** built into Vectric.

Let me give them a clean, practical rundown.

</details>

# Inlay Refresh — .250" / .125" Contrasting Wood

Here's the rundown for your Onefinity Foreman setup:

---

## The Two-Part Method (Pocket + Overlay)

This is the standard approach — cut a pocket in the base stock, cut a matching shape from contrasting wood, glue it in, flush-trim.

---

## Tools

| Tool | Purpose |
|------|---------|
| **1/8" flat-end mill** (2F, upcut or compression) | Detail cuts on the 1/8" inlay — tighter curves, inside corners |
| **1/4" flat-end mill** (2F upcut or compression) | Main pocket clearing in the base stock, profiling on the .250" overlay |
| **Flush-trim bit** (1/2" dia, bearing at tip or bearing above) | Final trim after gluing — or run a finish profile pass on the pocket wall first so it's clean for the overlay to seat into |
| **Downcut spiral** (optional, both 1/8" & 1/4") | If your top face of the base stock chippers — downcut keeps top surface clean on the pocket |

**For .250" inlay stock:** Use 1/4" EM for the profile and pocket work. The .250" inlay thickness gives you plenty of material for a clean glue surface and the flush-trim has meat to work with.

**For .125" inlay stock:** Switch to 1/8" EM for profiling — you need a bit that can cut tight features that match the thin stock. A 1/4" bit leaves .125" radius inside corners that won't accept .125
