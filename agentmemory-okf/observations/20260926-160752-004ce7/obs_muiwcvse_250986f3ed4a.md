---
type: Error
title: Skill create failed: description exceeds 60-char limit
description: skill_manage create operation for 'dxf-vector-files' rolled back
resource: agentmemory://observation/obs_muiwcvse_250986f3ed4a
tags: ["skill management", "description length limit", "DXF vector files", "ezdxf", "habilidades DXF", "error"]
timestamp: 2026-09-26T21:23:40.140473+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected the creation of the 'dxf-vector-files' skill because its YAML description field was 62 characters, exceeding the 60-character system-prompt budget. The entire batch was rolled back with no skills created. The detail must be moved into the skill body and the description shortened to a single sentence under 60 characters.

## Facts
- Action: create on skill 'dxf-vector-files' in category software-development
- Error: Description is 62 chars — new skills must fit the 60-char system-prompt budget
- Rule: one sentence, trigger first, ends with a period; index truncates longer descriptions to 57 chars + '...'
- Result: batch aborted, all touched skills rolled back, completed_before_failure: 0
- Skill content covers inspecting, recoloring, and transforming DXF vector drawings with ezdxf
- Author: hermes-curator, version: 1.0.0, license: MIT

## Concepts
- skill management
- description length limit
- DXF vector files
- ezdxf
- habilidades DXF

## Files
- `dxf-vector-files`

_Importance: 5 · Confidence: 1_
