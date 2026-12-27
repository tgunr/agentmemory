---
type: FileRead
title: Read Affinity 2 workflows skill file
description: SKILL.md for Affinity Photo 2 and Designer 2 image editing workflows
resource: agentmemory://observation/obs_mu7382xk_6b596f0fc7aa
tags: ["Affinity 2 workflows", "Erase blend mode", "Boolean operations", "cutouts", "image masking", "fileread"]
timestamp: 2026-09-18T15:02:39.314648+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

Read the SKILL.md documentation file describing modern Affinity 2 workflows for image editing, cutouts, masks, and creative effects. The file emphasizes using Erase blend mode over Boolean operations for raster cutouts, provides step-by-step instructions for creating transparent holes in images using grouped circles, and covers Boolean operation troubleshooting for vector shapes in Affinity Designer 2.

## Facts
- File path: /Users/davec/.hermes/skills/creative/affinity-workflows/SKILL.md
- Skill name: affinity-workflows, version 1.0.0, author Hermes Agent, license MIT
- Tags: affinity, photo, designer, cutout, mask, blend-mode, erase
- All instructions assume Affinity 2 interface; legacy Affinity 1 paths like Layer → Geometry do not exist
- Erase blend mode is the primary method for cutting transparent holes through raster images in Affinity 2
- Boolean operations only work between vector curves on the same layer, cannot be used on raster/photo layers
- Cutout circle method: import image, create circles with Ellipse Tool, Power Duplicate (Cmd+J), group layers, set circle blend mode to Erase, position group above image
- Boolean operation pitfall: if cutter is completely inside base shape, use Reverse Curve (Cmd+Shift+R) before Subtract
- References: references/erase-blend-mode.md and references/boolean-tricks.md
- File size: 3397 bytes, 84 lines, not truncated, not binary

## Concepts
- Affinity 2 workflows
- Erase blend mode
- Boolean operations
- cutouts
- image masking

## Files
- `/Users/davec/.hermes/skills/creative/affinity-workflows/SKILL.md`

_Importance: 4 · Confidence: 1_
