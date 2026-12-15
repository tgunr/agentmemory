---
type: discovery
title: Skill Discovery: cad-pattern-classifier
description: View details for the CAD pattern classification skill
resource: agentmemory://observation/obs_mx9hlnl2_c09495fa38c5
tags: ["CAD pattern classification", "DXF batch processing", "vector geometry digestion", "ezdxf", "dxf-colorize", "discovery"]
timestamp: 2026-12-04T21:19:46.598180+00:00
source: agentmemory
session_id: 20261204_151930_11de85
importance: 3
confidence: 1
---
# Summary

The user discovered the 'cad-pattern-classifier' skill, which is designed to automate the categorization of DXF vector files. It works by generating geometric digests and using rule-based or LLM-based classification to propose categories like ornament or mechanical profiles.

## Facts
- Skill name: cad-pattern-classifier
- Purpose: Batch classification of DXF drawings (artwork, mechanical, toolpath, etc.)
- Input: One or more DXF files; optional custom taxonomy
- Outputs: <base>_digest.json and <base>_verdict.json per file
- Dependencies: ezdxf for digestion, dxf-colorize for previews
- Key constraint: Never overwrite source files

## Concepts
- CAD pattern classification
- DXF batch processing
- vector geometry digestion
- ezdxf
- dxf-colorize

## Files
- `software-development/cad-pattern-classifier/SKILL.md`

_Importance: 3 · Confidence: 1_
