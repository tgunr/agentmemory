---
type: Error
title: Failed skill creation: cad-pattern-classifier description too long
description: skill_manage create action aborted due to 60-char description limit
resource: agentmemory://observation/obs_mulduorb_60bac3d3176f
tags: ["skill management", "DXF classification", "ezdxf", "CAD pattern classification", "batch processing", "error"]
timestamp: 2026-09-28T15:08:56.658375+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The skill_manage tool attempted to create the "cad-pattern-classifier" skill but failed because the provided description was 129 characters, exceeding the 60-character system-prompt budget. The system requires descriptions to be a single sentence with the trigger first and ending in a period, as longer text gets truncated to 57 chars + "..." in the skill index, destroying routing signal. The entire batch was aborted and all touched skills were rolled back.

## Facts
- Skill name: cad-pattern-classifier
- Action: create (failed)
- Category: software-development
- Error: description 129 chars exceeds 60-char system-prompt budget
- Requirement: one sentence, trigger first, ends with a period
- Index truncates longer descriptions to 57 chars + "...", destroying routing signal
- Batch aborted, all touched skills rolled back
- Failed index: 0, completed before failure: 0
- Intended purpose: classify vector CAD drawings (DXF/spline artwork, ornaments, mechanical profiles, toolpaths) in batch
- Tooling: ezdxf for local digests, dxf-colorize for previews
- Script: scripts/batch_classify.py

## Concepts
- skill management
- DXF classification
- ezdxf
- CAD pattern classification
- batch processing

## Files
- `scripts/batch_classify.py`

_Importance: 4 · Confidence: 1_
