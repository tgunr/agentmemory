---
type: Error
title: Skill patch refused: read-before-write required
description: skill_manage patch on references/abacus-ai.md for skill 'api-key-testing'
resource: agentmemory://observation/obs_mthicjz6_e586667d60e5
tags: ["skill management", "read-before-write", "skill_view", "error"]
timestamp: 2026-08-31T17:24:01.695740+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

A patch attempt to modify references/abacus-ai.md for skill api-key-testing was refused because the file content had not been loaded in the current review turn. The system enforces a read-before-write requirement: skill_view() must be called to load the content before any write operation can proceed.

## Facts
- Tool: skill_manage, action: patch
- Target file: references/abacus-ai.md
- Skill name: api-key-testing
- Error: Refusing background curator patch; current references/abacus-ai.md content has not been loaded in this review turn
- Required: Call skill_view(name) or skill_view(name, file_path=...) first, then retry the write using returned content
- _read_before_write_required: true

## Concepts
- skill management
- read-before-write
- skill_view

## Files
- `references/abacus-ai.md`

_Importance: 4 · Confidence: 1_
