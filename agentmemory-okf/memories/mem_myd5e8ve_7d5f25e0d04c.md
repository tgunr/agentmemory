---
type: Fact
title: Custom Remington 700 Stock — Abacus ChatLLM session, 2026-04-24
source: abacus |
description: Custom Remington 700 Stock — Abacus ChatLLM session, 2026-04-24
source: abacus | session: abacus:14eda56c70 | date: 2026-04-24 | messages: 6
deployment: ChatLLM Super Agent Deployment (9b6a28428) | ab
resource: agentmemory://memory/mem_myd5e8ve_7d5f25e0d04c
tags: ["abacus", "conversation", "chatllm", "abacus-session:14eda56c70", "abacus-deployment:9b6a28428", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:28:48.809Z
source: agentmemory
strength: 7
---
# Content

Custom Remington 700 Stock — Abacus ChatLLM session, 2026-04-24
source: abacus | session: abacus:14eda56c70 | date: 2026-04-24 | messages: 6
deployment: ChatLLM Super Agent Deployment (9b6a28428) | abacus_project: chatllm-teams | type: SUPER_AGENT
models: unknown
raw: ~/data/abacus-export/raw/14eda56c70.json | transcript: /home/davec/data/abacus-export/normalized/markdown/14eda56c70.md
record-sha256: e55de154 6330adf2 271a4f31 0c87d7f9 bd7d974f f4ce8107 93579802 70a62756 | content-sha256: f2e593cc 91f8180f f2d64251 d19093f3 d4040543 6d197a66 163149e3 41c0e8eb
USER [2026-04-24 17:15:49]: Create a custom stock for a Remington 700 using the R700.jpeg as a style with the Eagle.jpeg carved into the butt stock.

ASSISTANT [2026-04-24 17:22:54]: I'll help you design that custom Remington 700 stock with the eagle carving!

I'll help you create a custom Remington 700 stock with the R700 style and eagle carving on the buttstock. Let me break this down into a structured plan and execute it using the project's specialized skills.

```console
$ ls /home/ubuntu/skills/ 2>/dev/null; ls ~/.config/skills 2>/dev/null; find / -name "SKILL.md" 2>/dev/null | head -20
PDF-creator
cnc-engineer
docx-expert
figma-mockup
fitment-specialist
foundation-enforcer
icon-generator
motif-architect
pdf-ocr
/opt/hostedapp/node/root/nodejs/node_modules/dotenv/skills/dotenv/SKILL.md
/opt/hostedapp/node/root/nodejs/node_modules/dotenv/skills/dotenvx/SKILL.md
/opt/computersetup/abacusai_computer/tools/html2pdf/node_modules/playwright-core/lib/tools/trace/SKILL.md
/opt/computersetup/abacusai_computer/tools/html2pdf/node_modules/playwright-core/lib/tools/cli-client/skill/SKILL.md
/opt/computersetup/mcp_venv/lib/python3.11/site-packages/fastapi/.agents/skills/fastapi/SKILL.md
/opt/system_skills/docx-expert/SKILL.md
/opt/system_skills/accounting-and-finance/SKILL.md
/opt/system_skills/PDF-creator/SKILL.md
/opt/system_skills/business-card-gen/SKILL.md
/opt/system_skills/sales/SKILL.md
/opt/system_skills/figma-mockup/SKILL.md
/opt/system_skills/legal/SKILL.md
/opt/system_skills/excel-expert/SKILL.md
/opt/system_skills/doc-coauthoring/SKILL.md
/opt/system_skills/icon-generator/SKILL.md
/opt/system_skills/marketing/SKILL.md
/opt/system_skills/seo/SKILL.md
/opt/system_skills/customer-support/SKILL.md
/opt/system_skills/investment-banking/SKILL.md
/opt/system_skills/pdf-ocr/SKILL.md
```

```console
$ ls /home/ubuntu/skills/cnc-engineer /home/ubuntu/skills/foundation-enforcer /home/ubuntu/skills/motif-architect /home/ubuntu/skills/fitment-specialist 2>&1
/home/ubuntu/skills/cnc-engineer:
skill

/home/ubuntu/skills/fitment-specialist:
skill

/home/ubuntu/skills/foundation-enforcer:
Users

/home/ubuntu/skills/motif-architect:
skill
```

```console
$ find /home/ubuntu/skills -type f | head -50
/home/ubuntu/skills/foundation-enforcer/Users/davec/Downloads/skill/references/safety_notes.md
/home/ubuntu/skills/foundation-enforcer/Users/davec/Downloads/skill/SKILL.md
/home/ubuntu/skills/foundation-enforcer/Users/davec/Downloads/skill/examples/example_prompt.md
/home/ubuntu/skills/cnc-engineer/skill/SKILL.md
/home/ubuntu/skills/cnc-engineer/skill/.DS_Store
/home/ubuntu/skills/cnc-engineer/skill/examples/machining_sequence_example.md
/home/ubuntu/skills/cnc-engineer/skill/templates/gcode_template.md
/home/ubuntu/skills/fitment-specialist/skill/references/dimension_lookup_guide.md
/home/ubuntu/skills/fitment-specialist/skill/SKILL.md
/home/ubuntu/skills/motif-architect/skill/SKILL.md
/home/ubuntu/skills/motif-architect/skill/examples/example_prompt.md
```

```console
$ for f in /home/ubuntu/skills/foundation-enforcer/Users/davec/Downloads/skill/SKILL.md /home/ubuntu/skills/cnc-engineer/skill/SKILL.md /home/ubuntu/skills/fitment-specialist/skill/SKILL.md /home/ubuntu/skills/motif-architect/skill/SKILL.md /home/ubuntu/skills/foundation-enforcer/Users/davec/Downloads/skill/references/safety_notes.md /home/ubuntu/skills/fitment-specialist/skill/references/dimension_lookup_guide.md /home/ubuntu/skills/cnc-engineer/skill/examples/machining_sequence_example.md /home/ubuntu/skills/cnc-engineer/skill/templates/gcode_template.md /home/ubuntu/skills/motif-architect/skill/examples/example_prompt.md /home/ubuntu/skills/foundation-enforcer/Users/davec/Downloads/skill/examples/example_prompt.md; do echo "=========== $f ==========="; cat "$f"; done
=========== /home/ubuntu/skills/foundation-enforcer/Users/davec/Downloads/skill/SKILL.md ===========
# Foundation Enforcer Skill

## Description
Enforces consistent project boundaries for every CNC rifle stock design.

## Core Rules
- Every response must begin by confirming adherence to project instructions.
- All geometry must fit inside a 35" long × 6" high × 4" wide blank.
- Machine target is always the Onefinity CNC Redline Controller with rotary axis.
- Safety and legality warnings are mandatory in every output.
- Refuse any unsafe or illegal requests.

## Behavior
- Start every output with confirmation.
- Use numbered lists for machining sequences.
- Use bullet lists for materials and tools.
- Wrap all G-code in ```gcode blocks with a short explanation afterward.=========== /home/ubuntu/skills/cnc-engineer/skill/SKILL.md ===========
# Fitment Specialist Skill

## Description
Researches exact rifle specifications and creates precise inletting geometry.

## Mandatory Process
1. Identify the rifle model.
2. Look up receiver, action, bolt, and trigger-guard dimensions from reliable sources.
3. Design negative space (inletting) for drop-in fit.
4. Verify wall thickness remains safe within the 4-inch blank width.
5. Document the source of all dimensions.

## Behavior
- Always invoke this skill when a rifle model is named.
- Combine with motif architect output so carvings do not intersect inletting areas.
- Output dimensions in clear bullet lists before generating CAD steps.==
… [terminal output truncated]
```

```console
$ mkdir -p /home/ubuntu/remington_700_custom_stock/{cad,gcode,docs,assets}
cp /home/ubuntu/Uploads/R700.jpeg /home/ubuntu/remington_700_custom_stock/assets/reference_stock.jpeg
cp /home/ubuntu/Uploads/Eagle.jpeg /home/ubuntu/remington_700_custom_stock/assets/eagle_motif.jpeg
ls /home/ubuntu/remington_700_custom_stock/
assets
cad
docs
gcode
```

[web search: Remington 700 long action receiver dimensions length width inletting specs]

[web search: Remington 700 short action inletting dimensions trigger guard magazine box]

Now I'll generate the complete design package.

[artifact: remington_700_custom_stock/docs/00_Project_Report.md]

```markdown
# Remington 700 Custom CNC Rifle Stock — Complete Design Package

> **Foundation Enforcer Confirmation (mandatory):**
> This design complies with all declared project constraints:
> - Blank envelope: **35" (L) × 6" (H) × 4" (W)** — all geometry fits within.
> - Target machine: **Onefinity CNC Redline Controller with rotary (4th) axis**.
> - Safety & legality warnings are included.
> - No unsafe/illegal modifications requested or implemented.

---

## 1. Executive Summary

A modern laminated-style **thumbhole precision/varmint stock** for the **Remington 700 (long-action) bolt-action rifle**, with a raised cheek weld, beavertail forend, vertical pistol grip, and a **relief-carved Bald Eagle / American flag motif** on the left-side buttstock. All toolpaths are generated for a **3-axis + 4th-axis rotary** workflow on the Onefinity Redline.

| Parameter | Value |
|---|---|
| Blank Material | Laminated hardwood (birch/maple laminate recommended) |
| Blank Dims | 35.000 × 6.000 × 4.000 in |

```

[artifact: UI File Preview Created]

[artifact: remington_700_custom_stock/docs/01_Dimensions_Cheatsheet.md]

[file writing: /home/ubuntu/remington_700_custom_stock/docs/02_Tooling_Feeds_Speeds.csv]

[file writing: /home/ubuntu/remington_700_custom_stock/gcode/op01_face.nc]

[file writing: /home/ubuntu/remington_700_custom_stock/gcode/op04_rotary_rough.nc]

[file writing: /home/ubuntu/remington_700_custom_stock/gcode/op06_receiver_inlet.nc]

[file writing: /home/ubuntu/remington_700_custom_stock/gcode/op11_finish_rotary.nc]

[file writing: /home/ubuntu/remington_700_custom_stock/gcode/op12_eagle_relief.nc]

[file writing: /home/ubuntu/remington_700_custom_stock/gcode/op13_vcarve_detail.nc]

[file new: /home/ubuntu/remington_700_custom_stock/docs/01_Dimensions_Cheatsheet.md]

[file done: /home/ubuntu/remington_700_custom_stock/docs/01_Dimensions_Cheatsheet.md]

[file new: /home/ubuntu/remington_700_custom_stock/docs/02_Tooling_Feeds_Speeds.csv]

[file done: /home/ubuntu/remington_700_custom_stock/docs/02_Tooling_Feeds_Speeds.csv]

[file new: /home/ubuntu/remington_700_custom_stock/gcode/op01_face.nc]

[file done: /home/ubuntu/remington_700_custom_stock/gcode/op01_face.nc]

[file new: /home/ubuntu/remington_700_custom_stock/gcode/op04_rotary_rough.nc]

[file done: /home/ubuntu/remington_700_custom_stock/gcode/op04_rotary_rough.nc]

[file new: /home/ubuntu/remington_700_custom_stock/gcode/op06_receiver_inlet.nc]

[file done: /home/ubuntu/remington_700_custom_stock/gcode/op06_receiver_inlet.nc]

[file new: /home/ubuntu/remington_700_custom_stock/gcode/op11_finish_rotary.nc]

[file done: /home/ubuntu/remington_700_custom_stock/gcode/op11_finish_rotary.nc]

[file new: /home/ubuntu/remington_700_custom_stock/gcode/op12_eagle_relief.nc]

[file done: /home/ubuntu/remington_700_custom_stock/gcode/op12_eagle_relief.nc]

[file new: /home/ubuntu/remington_700_custom_stock/gcode/op13_vcarve_detail.nc]

[file done: /home/ubuntu/remington_700_custom_stock/gcode/op13_vcarve_detail.nc]

```

… [40474 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/14eda56c70.md] …

isolation)
- Use low-res STL in Onshape, high-res in CAM software
- Verify wall thickness with Onshape's Measure tool

**For CNC Machining:**
- Start with the low-res eagle STL for roughing toolpaths
- Use high-res STL only for finishing passes (smaller stepover)
- Consider 3-axis for main stock, isolate eagle for specialized passes
- Test feed rates on scrap wood first

---

## ❓ Need Help?

If you run into issues:
1. **Check the Quick Start Checklist** for common pitfalls
2. **Verify dimensions** against the CSV template
3. **Review the Eagle Integration Guide** for STL import issues
4. **Ask me!** I can clarify specific steps or troubleshoot problems

---

## 🎉 You're Ready to Build!

You now have:
- ✅ Production-ready AI-generated eagle relief
- ✅ Comprehensive 12-phase Onshape tutorial
- ✅ Parametric dimensions template (48 parameters)
- ✅ Eagle integration workflow
- ✅ Quick-start checklist

Everything is tailored for your Onefinity CNC Redline with rotary axis and the 35" × 6" × 4" wood blank constraint.

**Start with the Quick Start Checklist, then dive into the main tutorial. Happy modeling!** 🛠️

---

**Skills used: foundation-enforcer, motif-architect, fitment-specialist, cnc-engineer**

[artifact: remington_700_custom_stock/onshape_tutorial/R700_Stock_Onshape_Tutorial.md]

```markdown

```

[artifact: markdown Preview Created]

[artifact: remington_700_custom_stock/onshape_tutorial/Eagle_Integration_Guide.md]

```markdown

```

[artifact: markdown Preview Created]
