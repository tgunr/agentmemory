---
type: Observation
title: skill_view returned vectric-cam knowledge base
description: Tool call result for skill name "vectric-cam"
resource: agentmemory://observation/obs_mx9ipfoe_ef5dcc865828
tags: ["Vectric CAM", "CNC toolpaths", "post processors", "Aspire VCarve Cut2D", "observation"]
timestamp: 2026-12-04T21:50:42.590462+00:00
source: agentmemory
session_id: 20261204_155029_df98ae
importance: 4
confidence: 1
---
# Summary

The skill_view tool successfully returned the vectric-cam shared knowledge base, which documents Vectric CAM software workflows including toolpath strategies, post processors, tool databases, and CNC job setup for Aspire, VCarve, and Cut2D. The skill is stored locally under /Users/davec/.hermes/shared-skills/cnc-cam/vectric-cam and references multiple topic-specific markdown files and a preflight checklist template.

## Facts
- Tool: skill_view with name "vectric-cam"
- Skill path: vectric-cam/SKILL.md at /Users/davec/.hermes/shared-skills/cnc-cam/vectric-cam
- Skill version: 1.0.0, author: davec
- Covers Vectric Aspire, VCarve Pro/Desktop, Cut2D, PhotoVCarve workflows
- Topics: toolpaths, post processors (Onefinity/Redline, LinuxCNC), tool database, feeds/speeds, 2D/3D machining, troubleshooting
- Reference files include tool-database.md, 3d-roughing-finishing.md, two-sided-machining.md, vcarve.md, troubleshooting.md, post-processors.md, v-carving.md, aspire-basics.md
- Template: templates/cnc-job-preflight.md

## Concepts
- Vectric CAM
- CNC toolpaths
- post processors
- Aspire VCarve Cut2D

## Files
- `vectric-cam/SKILL.md`

_Importance: 4 · Confidence: 1_
