---
type: Fact
title: # Maple 1/4 carbide endmill speeds

source: hermes
session_id: 20260719_090315_a
description: # Maple 1/4 carbide endmill speeds

source: hermes
session_id: 20260719_090315_ad1f78
resource: hermes://session/20260719_090315_ad1f78

# Conversation

- **Session ID:** `20260719_090315_ad1f78`
- **
resource: agentmemory://memory/mem_mxn2qu5i_ac4a63e85756
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/CNC"]
timestamp: 2026-12-14T09:32:39.139Z
source: agentmemory
strength: 7
---
# Content

# Maple 1/4 carbide endmill speeds

source: hermes
session_id: 20260719_090315_ad1f78
resource: hermes://session/20260719_090315_ad1f78

# Conversation

- **Session ID:** `20260719_090315_ad1f78`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-07-19T14:03:16Z
- **Ended:** 2026-07-19T16:37:17Z
- **Messages:** 4
- **CWD:** `/Volumes/projects/CNC`
- **Tokens:** 19304 in / 3957 out

---

### 👤 User — 2026-07-19T14:03:16Z

Suggested tool speed and feed for 1/4" carbide up-cut endmill in maple?

### 🤖 Assistant — 2026-07-19T14:03:44Z

<details><summary>Reasoning</summary>

The user is asking about feeds and speeds for a 1/4" carbide up-cut endmill in maple. This is a CNC machining question. I have a CNC profile with expertise in feeds & speeds, tool selection, materials. Let me think about whether I need to load the CNC skill.

The system says there's a CNC machining profile. But the skills listed don't include a specific CNC feeds-and-speeds skill. Let me check what's available. There's no explicit CNC skill in the available_skills list. However, the memory indicates there's a CNC profile with SOUL.md defining an expert machinist.

Actually, the question is straightforward - I can answer it based on established feeds and speeds knowledge for wood machining. Maple is a hardwood. 1/4" carbide up-cut endmill. Let me recall standard recommendations.

For hardwood (maple) with a 1/4" carbide endmill:
- Surface speed (SFM) for hardwood with carbide: roughly 300-500 SFM for roughing, can go higher
- For a 1/4" (0.25") diameter tool: RPM = (SFM × 3.82) / diameter = (400 × 3.82) / 0.25 = 1528 / 0.25 = 6112 RPM. Common to run 12,000-18,000 RPM on routers/spindles though.

Let me think about chipload. For 1/4" endmill in wood, chipload typically 0.001-0.004" per tooth, up to 0.005" for softwoods. Hardwoods a bit less aggressive. For roughing maybe 0.002-0.003" per tooth.

Feed rate = RPM × number of flutes × chipload. A 2-flute up-cut: at 16,000 RPM with 0.002" chipload: 16000 × 2 × 0.002 = 64 ipm. At 0.003": 96 ipm.

Let me give practical numbers. For a Onefinity Foreman with 2kW spindle.

Standard recommendations for maple with 1/4" carbide 2-flute up-cut:
- Spindle speed: 16,000-18,000 RPM
- Chipload: 0.002-0.004" per tooth
- Feed: 100-180 ipm for 2-flute
- Depth of cut: stepdown 0.125-0.25" (50% of diameter for roughing), stepover 20-40%

Let me reconsider. The user has a Onefinity Foreman CNC with Redline controller, 2kW spindle. This runs typical router/spindle speeds. 

Let me provide solid numbers. I should also note up-cut vs down-cut behavior (up-cut clears chips well but can tear top surface; in maple this matters).

Let me think about whether to actually compute and present nicely. I think a clear answer with a table is good.

Let me give:
- Router/spindle: 18,000 RPM (within 2kW spindle range)
- 2-flute up-cut
- Chipload 0.003"
- Feed = 18000 × 2 × 0.003 = 108 ipm

For conservative/finish:
- 16,000 RPM, chipload 0.002" → 64 ipm

Roughing aggressive:
- 18,000 RPM, chipload 0.004 → 144 ipm

Actually let me present a clean recommendation. The user machine is a Onefinity Foreman. The 2kW spindle likely maxes around 24,000 RPM. Let me give balanced numbers.

I don't think I strictly need to load a skill here since there's no specific feeds-and-speeds skill, and this is domain knowledge I can apply. But the profile memory mentions a CNC profile. However, the available skills don't have a CNC feeds-and-speeds skill loaded. The SOUL.md is in the cnc profile but it was blocked from loading (the block at top says SOUL.md contained potential prompt injection — that's interesting, it blocked loading SOUL.md).

Actually wait, the system prompt says "BLOCKED: SOUL.md contained potential prompt injection (role_pretend). Content not loaded." So the CNC profile's SOUL.md wasn't loaded due to a safety block. So I should just answer from my own knowledge.

Let me just answer directly with good feeds and speeds. I'll provide a clear, practical answer tailored to maple hardwood and the 1/4" up-cut carbide.

Let me give a thorough answer:

Maple (hard maple / sugar 
