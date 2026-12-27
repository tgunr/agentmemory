---
type: FileRead
title: Read Affinity 2 workflows SKILL.md
description: Affinity 2 (Photo/Designer) cutouts, masks, and blend-mode workflows
resource: agentmemory://observation/obs_mu72ysir_6af688ac5b17
tags: ["Erase blend mode", "Boolean operations", "Affinity 2 cutouts", "Power Duplicate", "fileread"]
timestamp: 2026-09-18T14:55:25.919854+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

Read the Affinity 2 workflows skill document describing modern Affinity Photo 2 and Designer 2 techniques. Key takeaway: Erase blend mode is the primary method for cutting holes in raster images, while Boolean operations are restricted to vector shapes and accessed through the top toolbar.

## Facts
- File path: /Users/davec/.hermes/skills/creative/affinity-workflows/affinity-workflows/SKILL.md
- Skill name: affinity-workflows, version 1.0.0, author Hermes Agent, license MIT
- Primary cutout method in Affinity 2 is Erase blend mode, not Boolean operations
- Erase blend mode: used on raster images, creates transparent holes, non-destructive
- Boolean operations only work on vector shapes, not raster/photo layers; accessed via top toolbar icons (Add/Subtract/Intersect/Exclude)
- Cutout circles workflow: import image, create circles with Ellipse Tool, Power Duplicate Cmd+J, set blend mode to Erase, position above image
- Boolean Subtract pitfall: inner shape completely inside base requires Reverse Curve (Cmd+Shift+R) via Node Tool
- References: references/erase-blend-mode.md and references/boolean-tricks.md

## Concepts
- Erase blend mode
- Boolean operations
- Affinity 2 cutouts
- Power Duplicate

## Files
- `/Users/davec/.hermes/skills/creative/affinity-workflows/affinity-workflows/SKILL.md`

_Importance: 3 · Confidence: 1_
