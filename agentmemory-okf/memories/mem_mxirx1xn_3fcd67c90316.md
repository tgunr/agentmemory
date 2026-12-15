---
type: Fact
title: # Cutting 1.6 mm balsa on X20P3 80 W

source: hermes
session_id: local-7af50b71b
description: # Cutting 1.6 mm balsa on X20P3 80 W

source: hermes
session_id: local-7af50b71b6623d971cb714eb1cc57c54420ebebda86847b6a0015f7111565eeb
resource: hermes://session/local-7af50b71b6623d971cb714eb1cc57c5
resource: agentmemory://memory/mem_mxirx1xn_3fcd67c90316
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Equipment/P3"]
timestamp: 2026-12-11T09:18:28.681Z
source: agentmemory
strength: 7
---
# Content

# Cutting 1.6 mm balsa on X20P3 80 W

source: hermes
session_id: local-7af50b71b6623d971cb714eb1cc57c54420ebebda86847b6a0015f7111565eeb
resource: hermes://session/local-7af50b71b6623d971cb714eb1cc57c54420ebebda86847b6a0015f7111565eeb

# Conversation

- **Session ID:** `local-7af50b71b6623d971cb714eb1cc57c54420ebebda86847b6a0015f7111565eeb`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-09T23:48:35Z
- **Ended:** 2026-12-10T14:57:33Z
- **Messages:** 28
- **CWD:** `/Volumes/projects/Equipment/P3`
- **Tokens:** 147812 in / 6488 out

---

### 👤 User — 2026-12-09T23:48:37Z

give me a cutting range for a 1.6 mm balsa sheet on an X20P3 80 W CO2 laser

### 🤖 Assistant — 2026-12-09T23:48:44Z

<details><summary>Reasoning</summary>

The user asks for cutting range for 1.6 mm balsa on XTool X20P3 80W CO2 laser. Wait — X20P3? Hmm. There's an XTool P3 (80W CO2). "X20P3" maybe a product naming. Anyway, they want cutting parameters. I should check skills: cnc-cam category has xtool-material-merge, project-cnc, vectric-cam. Also 3d-printing... The xtool-material-merge skill sounds relevant (XTool material settings). Let me load it. Also perhaps slicer-automation isn't relevant.

I should be honest: exact settings depend on material batch, focus, air assist. Provide a starting range: for 80W CO2, 1.6mm balsa cuts easily. Typical: power 20-30%, speed 20-30 mm/s, 1 pass. Let me check the skill first for any table.

Let me load xtool-material-merge skill.

</details>

**Tool call: skill_view**

```json
{
  "name": "xtool-material-merge"
}
```

### 🤖 Assistant — 2026-12-09T23:49:03Z

<details><summary>Reasoning</summary>

That skill is about merging .mxs, not cutting params. Not directly helpful. Maybe there's a project-cnc skill or vector settings. But the real question is a general laser parameter question. I should answer from knowledge, and note that exact values depend on material/focus.

Wait, "X20P3" — likely the xTool P3 (80W CO2). Hmm, "X20P3" could be a sticker code. Anyway, 80W CO2.

For 1.6mm balsa:
- CO2 10.6µm absorbs well in wood.
- 80W is a lot for 1.6mm balsa. Typical starting point: power 15–25%, speed 25–40 mm/s (1500–2400 mm/min), 1 pass, air assist low/off (balsa is light and blows around; low air assist), focus on top surface.
- For clean edges without charring: higher speed, moderate power. Single pass.
- In xTool units: power %, speed mm/s, passes.
- xTool Studio default for 2mm basswood at 80W might be ~30% / 30 mm/s.

I should give a range and a test-matrix method (speed/power grid). Also note kerf ~0.1–0.2 mm, and that balsa burns easily; use air assist low, focus, tape/masking optional.

Also mention: cut on a honeycomb with low air, and thin balsa may need to be pinned down.

The skills list: nothing matching. There's project-cnc, vectric-cam, svg-cut-screen... none for laser params specifically. I could note that I'd save a skill? Maybe not needed.

Also I could offer to generate a test grid file. But keep concise-ish with technical detail.

Should I mention the exact machine? "X20P3" - I'm not sure that's a real model. I'll treat it as the user's 80W CO2 xTool. Maybe gently say I'm treating it as the 80W CO2 P3-class machine.

Give a table:

| Goal | Power | Speed | Passes |
- Cut through, minimal char: 18–25%, 30–40 mm/s, 1
- Cut through, reliable: 25–35%, 20–30 mm/s, 1
- Very clean edge (slightly slower char-free): 15–20%, 35–45 mm/s

Hmm, need to be careful: at 80W, 20% = 16W which is plenty for 1.6mm balsa. Typical CO2 cutting 1.6mm balsa needs maybe 10-20W at moderate speed. So 15-25% at 25-35 mm/s is reasonable.

Also mention max speed limit of machine (P3 goes up to 600 mm/s? Actually xTool P3 speed up to 600 mm/s engraving). Cutting speeds in the tens.

Provide a test matrix: 3x3 grid power {15,20,25} × speed {20,30,40}.

Also focus: balsa warps; use a flat bed, magnets/tape, focus on surface, and use the machine's auto-focus with material thickness 1.6mm.

Air assist: low/off for balsa to prevent flame and blowing; but some air helps clear. Recommend low.

Also mention kerf ~0.15mm and slot fitting compensation.

I'll answer directly, with a table and a test-procedure, no tool calls needed. Keep it reas
