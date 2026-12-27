---
type: CommandRun
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create operation for 'slicer-automation' aborted and rolled back
resource: agentmemory://observation/obs_mupil2lu_1ddb04511006
tags: ["PrusaSlicer Lua plugins", "skill management", "headless slicing automation", "description length constraint", "commandrun"]
timestamp: 2026-10-01T12:32:30.832610+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A create operation for the slicer-automation skill was rejected because its description field was 134 characters, well over the 60-character limit. The entire batch was rolled back with no skills completed. The skill concerns PrusaSlicer Lua plugin authoring, headless slicing, and slicer-side automation, and the detail should be relocated to the skill body while the description is shortened.

## Facts
- Skill name: slicer-automation, version 1.0.0, author hermes-curator
- Error: description 134 chars exceeds 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Skill index truncates long descriptions to 57 chars + "...", destroying routing signal
- Batch aborted, all touched skills rolled back; completed_before_failure: 0
- Remediation: move descriptive detail into the skill body, keep description under 60 chars

## Concepts
- PrusaSlicer Lua plugins
- skill management
- headless slicing automation
- description length constraint

## Files
- `skill_manage`

_Importance: 5 · Confidence: 1_
