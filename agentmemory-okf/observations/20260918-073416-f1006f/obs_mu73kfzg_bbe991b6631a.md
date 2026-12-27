---
type: CommandRun
title: Inspected Affinity 2 workflow skill and boolean reference docs
description: Read Affinity skill metadata and boolean-operation guidance from the Hermes creative skills directory
resource: agentmemory://observation/obs_mu73kfzg_bbe991b6631a
tags: ["Affinity 2", "Affinity Photo", "Affinity Designer", "Boolean operations", "Subtract", "Reverse Curve", "Node Tool", "Erase blend mode", "commandrun"]
timestamp: 2026-09-18T15:12:16.105298+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

The command inspected Affinity 2 workflow documentation and revealed that boolean operations are toolbar-based and vector-only. A documented pitfall covers subtract operations when the cutter is fully inside the base shape, requiring a curve reversal before retrying. These details are useful for future Affinity image-editing and cutout tasks.

## Facts
- Reference directory contains affinity-workflows-main.md, boolean-tricks.md, erase-blend-mode.md, and session-notes.md.
- One SKILL.md describes Affinity 2 Photo and Designer workflows for image editing, cutouts, masks, and creative effects, and explicitly excludes legacy Affinity 1 paths such as Layer → Geometry.
- Skill metadata lists name affinity-workflows, version 1.0.0, author Hermes Agent, license MIT, and tags affinity, photo, designer, cutout, mask, blend-mode, erase, boolean.
- Boolean operations apply only to vector shapes, not raster images; controls are in the top toolbar when shapes are selected, with icons for Add (union), Subtract, Intersect, and Exclude.
- Subtract workflow: right-click shapes and Convert to Curves, select both shapes with the bottom shape as base and top shape as cutter, then click Subtract in the top toolbar so the top shape cuts a hole in the bottom shape.
- If Subtract does nothing when the cutter is completely inside the base shape, select the inner shape with the Node Tool, click Reverse Curve (Cmd+Shift+R), then use Subtract.
- The skill references references/erase-blend-mode.md for Erase blend mode documentation and references/boolean-tricks.md for Boolean troubleshooting and advanced techniques.

## Concepts
- Affinity 2
- Affinity Photo
- Affinity Designer
- Boolean operations
- Subtract
- Reverse Curve
- Node Tool
- Erase blend mode
- vector shapes

## Files
- `~/.hermes/skills/creative/affinity-workflows/SKILL.md`
- `~/.hermes/skills/creative/affinity-workflows/affinity-workflows/SKILL.md`
- `~/.hermes/skills/creative/affinity-workflows/references/affinity-workflows-main.md`
- `~/.hermes/skills/creative/affinity-workflows/references/boolean-tricks.md`
- `~/.hermes/skills/creative/affinity-workflows/references/erase-blend-mode.md`
- `~/.hermes/skills/creative/affinity-workflows/references/session-notes.md`

_Importance: 5 · Confidence: 1_
