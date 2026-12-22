---
type: Observation
title: Loaded affinity-workflows skill for Affinity 2 photo and designer tasks
description: Skill documentation covers cutouts, masks, and creative effects using the modern Affinity 2 interface
resource: agentmemory://observation/obs_mujvsias_8f0e4cc0f342
tags: ["Affinity 2", "Erase blend mode", "cutouts and masks", "Power Duplicate", "Boolean operations", "vector shapes", "non-destructive editing", "observation"]
timestamp: 2026-09-27T13:55:35.713963+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The agent loaded the affinity-workflows skill to get guidance on Affinity 2 image editing workflows. The documentation emphasizes Erase blend mode for non-destructive cutouts and warns that Boolean operations are limited to vector shapes in Designer. This matters because using the wrong blend mode or applying Boolean ops to raster layers can cause failures or unwanted edits.

## Facts
- The affinity-workflows skill targets Affinity Photo 2 and Affinity Designer 2 and explicitly excludes legacy Affinity 1 paths such as Layer → Geometry.
- Primary cutout method is the Erase blend mode: group the image with vector or rasterized circle/shape layers, set each circle layer's blend mode to Erase, and place the group above the image to create transparent holes.
- Vector circles are preferred because they remain editable; rasterized circles should only be used after finishing shape and size edits.
- Grid creation uses the Ellipse Tool with Shift-drag for perfect circles and Power Duplicate (Cmd+J), with Move Tool transform offsets for precise X/Y placement.
- Boolean operations in Affinity Designer 2 work only on vector shapes, not raster or photo layers, and are accessed from the top toolbar as Add, Subtract, Intersect, and Exclude.
- If Subtract does nothing when the cutter is completely inside the base shape, use the Node Tool and click Reverse Curve (Cmd+Shift+R) before subtracting.
- The skill includes references to references/erase-blend-mode.md and references/boolean-tricks.md.

## Concepts
- Affinity 2
- Erase blend mode
- cutouts and masks
- Power Duplicate
- Boolean operations
- vector shapes
- non-destructive editing

## Files
- `creative/affinity-workflows/SKILL.md`
- `references/erase-blend-mode.md`
- `references/boolean-tricks.md`

_Importance: 3 · Confidence: 1_
