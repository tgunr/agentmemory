---
type: FileRead
title: Read affinity-workflows SKILL.md
description: Affinity 2 (Photo, Designer) image editing and cutout workflows documentation
resource: agentmemory://observation/obs_mu736k5v_be8c16cb3ae3
tags: ["Affinity 2 workflows", "Erase blend mode", "Boolean operations", "raster cutouts", "vector shapes", "fileread"]
timestamp: 2026-09-18T15:01:28.337926+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

Read the SKILL.md file for the affinity-workflows skill, which documents modern Affinity Photo 2 and Affinity Designer 2 workflows for image editing, cutouts, masks, and creative effects. Key techniques covered include using Erase blend mode for non-destructive raster cutouts and Boolean operations for vector shape manipulation in Designer 2. This establishes the foundation for Affinity 2-specific creative automation workflows.

## Facts
- SKILL.md defines affinity-workflows skill v1.0.0 by Hermes Agent, MIT licensed
- Skill focuses exclusively on Affinity 2 interface; legacy Affinity 1 paths like "Layer → Geometry" do not exist in Affinity 2
- Erase blend mode is the primary method for cutting transparent holes through raster images; cannot be used on vector shapes
- Boolean operations (Add, Subtract, Intersect, Exclude) only work on vector curves on the same layer, located in top toolbar not Layer menu
- Reverse Curve shortcut for inside-shape Subtract issues is Cmd+Shift+R
- References files: references/erase-blend-mode.md and references/boolean-tricks.md

## Concepts
- Affinity 2 workflows
- Erase blend mode
- Boolean operations
- raster cutouts
- vector shapes

## Files
- `/Users/davec/.hermes/skills/creative/affinity-workflows/affinity-workflows/SKILL.md`

_Importance: 3 · Confidence: 1_
