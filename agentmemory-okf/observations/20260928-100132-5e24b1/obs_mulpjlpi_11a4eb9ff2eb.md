---
type: FileRead
title: Read cad-pattern-classifier taxonomy reference
description: Classification labels for CAD pattern types
resource: agentmemory://observation/obs_mulpjlpi_11a4eb9ff2eb
tags: ["CAD pattern classification", "taxonomy labels", "geometry-based classification", "fileread"]
timestamp: 2026-09-28T20:36:14.873962+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

Read the taxonomy reference file for the cad-pattern-classifier skill, which defines six classification labels (ornament, mechanical_profile, toolpath, sheet_drawing, artwork, unknown) used to categorize CAD patterns by geometry and intent. The file is designated as the source of truth for label definitions so prompts stay consistent, with project-specific labels preferred when adopted.

## Facts
- Skill: cad-pattern-classifier, file: references/taxonomy.md
- Labels defined: ornament, mechanical_profile, toolpath, sheet_drawing, artwork, unknown
- ornament: curvilinear repeating decorative motifs, often closed splines; likely screen print/mold artwork/laser engrave fill
- mechanical_profile: closed cut profiles, consistent line types, machined/lasercut part outlines
- toolpath: open/closed paths with travel semantics, CAM output
- sheet_drawing: dimensions, text, layers like DIM/CUT, deliverable paper drawing
- artwork: freeform illustration-style vectors, engraved or UV printed
- unknown: insufficient evidence from geometry
- Project-specific labels preferred if adopted; this file is source of truth for label definitions

## Concepts
- CAD pattern classification
- taxonomy labels
- geometry-based classification

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/references/taxonomy.md`

_Importance: 3 · Confidence: 1_
