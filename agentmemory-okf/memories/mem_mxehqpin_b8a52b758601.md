---
type: Fact
title: # Acrylic panel cover removal for UV print

source: hermes
session_id: local-e73
description: # Acrylic panel cover removal for UV print

source: hermes
session_id: local-e731a0bfc47ccee8def08b5eef6b7ffc536ce4bbc4f221ae54f4cdc42cf88d5c
resource: hermes://session/local-e731a0bfc47ccee8def08b5ee
resource: agentmemory://memory/mem_mxehqpin_b8a52b758601
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Software/Xtool Studio"]
timestamp: 2026-12-09T09:19:05.655Z
source: agentmemory
strength: 7
---
# Content

# Acrylic panel cover removal for UV print

source: hermes
session_id: local-e731a0bfc47ccee8def08b5eef6b7ffc536ce4bbc4f221ae54f4cdc42cf88d5c
resource: hermes://session/local-e731a0bfc47ccee8def08b5eef6b7ffc536ce4bbc4f221ae54f4cdc42cf88d5c

# Conversation

- **Session ID:** `local-e731a0bfc47ccee8def08b5eef6b7ffc536ce4bbc4f221ae54f4cdc42cf88d5c`
- **Source:** local
- **Model:** kilo-auto/frontier
- **Started:** 2026-12-05T22:39:02Z
- **Messages:** 28
- **CWD:** `/Volumes/projects/Software/Xtool Studio`
- **Tokens:** 42 in / 2276 out

---

### 👤 User — 2026-12-05T22:39:52Z

when cutting a 1/8 or 3 mm acrylic panel to be used as a stained glass background with a UV print on top should the cover be removed from both sides? I know it needs to be removed from the top for printing

### 🤖 Assistant — 2026-12-05T22:40:03Z

<details><summary>Reasoning</summary>

**Distinguishing materials for adhesion**

I need to differentiate between laser and flame masking paper, particularly focusing on the plastic and UV adhesion aspects. It’s important to understand how these materials interact with UV light and what kind of adhesion they offer. I want to ensure I'm clear on the specifics of each type, so I can help with whatever decisions need to be made regarding their use. Let's explore the details of this topic!

</details>

**Tool call: skill_view**

```json
{
  "name": "3d-printing"
}
```

### 🤖 Assistant — 2026-12-05T22:40:11Z

No—you can usually **leave the protective cover on the back** while cutting and printing. It helps protect the acrylic from scratches and residue until you’re ready to assemble the piece.

For a **laser-cut** panel, the type of cover matters:

- **Paper masking:** Usually safe to leave on, provided the acrylic supplier and laser manufacturer approve it. Watch for charring or flame.
- **Plastic film:** Check the manufacturer’s guidance. Some films can melt, leave residue, or increase fire risk; remove it if its suitability is unknown.

Remove the top cover before UV printing, then clean the surface according to your printer or ink manufacturer’s instructions. Avoid ammonia-based glass cleaners, which can damage acrylic.

Remove the back cover before final assembly, especially if it will be visible or glued. If you’re cutting *after* printing, protect the print from smoke and test a scrap first—the laser can damage or discolor ink near the cut.

### 👤 User — 2026-12-05T22:42:32Z

for the UV printing what laser settings for 3mm cast acrylic on xtool P3 80w

### 🤖 Assistant — 2026-12-05T22:42:39Z

<details><summary>Reasoning</summary>

**Researching P3 80w model**

I need to gather detailed information about the actual P3 80w model. I’m thinking about what specific aspects are important, like its features, specifications, and performance. It's possible I should also look for reviews or user feedback to get a better sense of its functionality in real-life applications. Getting a comprehensive understanding will help me provide accurate insights. Let’s dive into the details to clarify everything about this model.

</details>

**Tool call: web_search**

```json
{
  "query": "xTool P3 80W 3mm cast acrylic cut settings speed power UV print"
}
```

### 🤖 Assistant — 2026-12-05T22:42:46Z

For cutting **3 mm cast acrylic** on the **xTool P3 80W CO₂**, I’d start with:

| Setting | Starting point |
|---|---:|
| Operation | Cut |
| Power | **80%** |
| Speed | **20 mm/s** |
| Passes | **1** |
| Material thickness | **3 mm**, or the measured thickness |
| Focus | Autofocus on the acrylic surface |
| Air assist | On |

That’s a starting point for a **test cut**, not a verified setting for your particular sheet. One published P3 setting is [80% at 22 mm/s](https://settings.makerfoundryco.com/settings/541e6f6f-6f8c-4815-8a7e-abfe47308cde); another lists [80% at 19 mm/s for clear 3 mm acrylic](https://www.celebrationwarehouse.com/pages/xtool-laser-settings). If your test doesn’t cut through cleanly, reduce the speed a little.

For the cleanest UV-printing surface, I’d **cut first, then remove the top film and print**. Leave the bottom masking on if it’s laser-safe, and remove it after printing or before assembly. Use exhaust, stay with the machine, and watch for flame.

If
