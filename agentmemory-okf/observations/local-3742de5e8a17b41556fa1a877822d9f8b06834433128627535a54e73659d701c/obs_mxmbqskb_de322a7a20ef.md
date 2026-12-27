---
type: discovery
title: Vectric CAM skill viewed via skill_view
description: skill_view returned vectric-cam knowledge base content
resource: agentmemory://observation/obs_mxmbqskb_de322a7a20ef
tags: ["Vectric CAM", "CNC toolpaths", "post processors", "tool database", "G-code output", "discovery"]
timestamp: 2026-12-13T20:56:48.923624+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the complete Vectric CAM skill content, establishing a structured knowledge base for Vectric software (Aspire, VCarve, Cut2D) including product tiers, core workflow, Z-axis conventions, and linked reference/template files. This provides the agent with CNC/CAM domain context for Vectric-specific machining questions.

## Facts
- Tool: skill_view, skill name: vectric-cam, status: ok, duration: 145ms
- Description: Vectric CAM knowledge base covering Aspire, VCarve, Cut2D workflows, toolpath strategies, post processors, tool databases, and CNC job setup
- Version: 1.0.0, author: davec
- Skill path: vectric-cam/SKILL.md
- Skill directory: /Users/davec/.hermes/shared-skills/cnc-cam/vectric-cam
- Product tiers: Aspire (Full), VCarve Pro (Mid), VCarve Desktop (Mid), Cut2D (Basic), PhotoVCarve (Specialty)
- Core workflow: Import/Draw → Toolpaths → Preview → Post Process → CNC Control
- Z convention: top-down, material surface = Z0, positive above, negative into material
- 8 reference files linked: asprite-basics, vcarve, two-sided-machining, v-carving, 3d-roughing-finishing, tool-database, post-processors, troubleshooting
- 1 template linked: cnc-job-preflight.md

## Concepts
- Vectric CAM
- CNC toolpaths
- post processors
- tool database
- G-code output

## Files
- `vectric-cam/SKILL.md`
- `/Users/davec/.hermes/shared-skills/cnc-cam/vectric-cam`

_Importance: 5 · Confidence: 1_
