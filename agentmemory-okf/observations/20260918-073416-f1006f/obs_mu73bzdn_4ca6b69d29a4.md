---
type: FileRead
title: Read affinity-workflows SKILL.md (Affinity 2)
description: Affinity 2 Photo/Designer workflow skill, truncated at 60/84 lines
resource: agentmemory://observation/obs_mu73bzdn_4ca6b69d29a4
tags: ["Affinity 2", "Erase blend mode", "cutout workflow", "Boolean operations", "Power Duplicate", "fileread"]
timestamp: 2026-09-18T15:05:41.336661+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

The skill file documents Affinity 2 workflows, emphasizing Erase blend mode as the primary non-destructive cutout technique for raster images and clarifying that Boolean operations apply only to vector curves. The visible portion covers the cutout-circles procedure and grid tips; the Boolean Operations section was cut off at line 60.

## Facts
- File path: /Users/davec/.hermes/skills/creative/affinity-workflows/SKILL.md (84 lines, 3397 bytes)
- Skill covers Affinity 2 (Photo, Designer) workflows for image editing, cutouts, masks, and creative effects; explicitly excludes legacy Affinity 1 paths
- Primary cutout method in Affinity 2 is Erase blend mode, not Boolean operations
- Erase blend mode cuts transparent holes through raster images and works with vector or rasterized circles
- Boolean operations only combine/modify vector shapes on the same layer and cannot be used on raster/photo layers
- Cutout circle workflow: import image on pixel layer, create circles via Ellipse Tool, group image+circles (Cmd+G), set each circle blend mode to Erase, position group above image
- Vector circles preferred (editable); rasterized circles only when done editing shape/size
- Grid tips: Power Duplicate (Cmd+J), Transform Mode precise X/Y offsets, Snap to Grid (View menu)
- Read was truncated; lines 61-84 (Boolean Operations section) not shown

## Concepts
- Affinity 2
- Erase blend mode
- cutout workflow
- Boolean operations
- Power Duplicate

## Files
- `/Users/davec/.hermes/skills/creative/affinity-workflows/SKILL.md`

_Importance: 3 · Confidence: 1_
