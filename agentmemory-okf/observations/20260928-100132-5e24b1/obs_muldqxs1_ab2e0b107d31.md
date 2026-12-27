---
type: CommandRun
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage batch aborted, all operations rolled back
resource: agentmemory://observation/obs_muldqxs1_ab2e0b107d31
tags: ["skill management", "DXF pattern inspection", "description length constraint", "batch rollback", "commandrun"]
timestamp: 2026-09-28T15:06:01.726245+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

A skill_manage batch attempted to create a DXF pattern inspection skill and write an inspection recipe, but aborted because the skill description (104 chars) exceeded the 60-character system-prompt budget. No changes were persisted. Future skill descriptions must be a single sentence starting with the trigger and ending with a period, with all detail placed in the skill body.

## Facts
- Operation: create skill 'dxf-pattern-inspection' (category: dxf) — failed
- Operation: write_file DXF pattern inspection recipe — failed (batch rolled back)
- Error: description is 104 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Index truncates descriptions over 57 chars to 57 + '...', destroying routing signal
- Completed before failure: 0; all touched skills rolled back
- Detail must be moved into the skill body, not the description field

## Concepts
- skill management
- DXF pattern inspection
- description length constraint
- batch rollback

## Files
- `dxf-pattern-inspection`

_Importance: 4 · Confidence: 1_
