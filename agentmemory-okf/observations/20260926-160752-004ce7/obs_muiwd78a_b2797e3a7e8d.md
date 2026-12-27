---
type: Error
title: Skill create failed: description exceeds 60-char limit
description: skill_manage create on 'dxf-vector-files' rolled back
resource: agentmemory://observation/obs_muiwd78a_b2797e3a7e8d
tags: ["skill management", "description length constraint", "ezdxf", "DXF vector files", "error"]
timestamp: 2026-09-26T21:23:54.966850+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

A skill_manage create operation for 'dxf-vector-files' failed because the YAML description field was 66 characters, exceeding the 60-character system-prompt budget. The system requires new skill descriptions to be a single sentence starting with the trigger and ending with a period; longer descriptions get truncated to 57 chars plus ellipsis, which destroys the routing signal. The entire batch was rolled back with no skills created.

## Facts
- Action: create skill 'dxf-vector-files' in category software-development
- Description field was 66 chars, exceeding the 60-char system-prompt budget
- Rule: new skill descriptions must be one sentence, trigger first, ending with a period
- Skill index truncates descriptions over 60 chars to 57 chars + '...', destroying routing signal
- Error: batch aborted, all touched skills rolled back, completed_before_failure: 0
- Failed index: 0
- Skill content covers DXF inspection/recoloring with ezdxf, ACI colors, flattening, non-destructive variants

## Concepts
- skill management
- description length constraint
- ezdxf
- DXF vector files

## Files
- `dxf-vector-files`

_Importance: 5 · Confidence: 1_
