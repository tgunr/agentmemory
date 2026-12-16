---
type: discovery
title: Skill Discovery: cad-pattern-classifier
description: Detailed documentation for batch DXF classification skill
resource: agentmemory://observation/obs_muldz8iy_d4ec13951ae2
tags: ["DXF classification", "vector geometry analysis", "batch processing", "ezdxf", "dxf-colorize", "discovery"]
timestamp: 2026-09-28T15:12:28.902566+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The user inspected the 'cad-pattern-classifier' skill. This tool is designed to automate the categorization of DXF vector drawings by analyzing geometry, layer names, and entity counts, providing digests and classification verdicts.

## Facts
- Skill name: cad-pattern-classifier
- Purpose: Classify DXF drawings in batch using feature digests and previews
- Outputs: <base>_digest.json (features) and <base>_verdict.json (classification results)
- Dependencies: ezdxf for local digestion, dxf-colorize for previews
- Main script: scripts/batch_classify.py
- Key invariant: Never overwrite source files; all outputs are new files

## Concepts
- DXF classification
- vector geometry analysis
- batch processing
- ezdxf
- dxf-colorize

## Files
- `software-development/cad-pattern-classifier/SKILL.md`

_Importance: 4 · Confidence: 1_
