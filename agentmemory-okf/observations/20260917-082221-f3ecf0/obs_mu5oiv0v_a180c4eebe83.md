---
type: Error
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create action for 'apple-messages-evidence' rejected
resource: agentmemory://observation/obs_mu5oiv0v_a180c4eebe83
tags: ["skill_manage create validation", "description length constraint (60 chars)", "iMessage/SMS/RCS transcript extraction from macOS chat.db", "skill creation rollback on batch failure", "error"]
timestamp: 2026-09-17T15:23:21.869611+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

A skill_manage create operation for 'apple-messages-evidence' (category: apple) failed because the skill description was 88 characters, exceeding the 60-character system-prompt budget. The system requires descriptions to be one sentence with the trigger first, ending in a period, and moves detail into the skill body. The entire batch was aborted and all touched skills were rolled back.

## Facts
- Skill name: apple-messages-evidence, category: apple, action: create
- Error: description is 88 chars; new skills must fit 60-char system-prompt budget
- Description must be one sentence, trigger first, ends with a period
- Skill index truncates longer descriptions to 57 chars + "...", destroying routing signal
- Batch aborted; all touched skills rolled back
- Skill content covers extracting iMessage/SMS/RCS transcripts from ~/Library/Messages/chat.db

## Concepts
- skill_manage create validation
- description length constraint (60 chars)
- iMessage/SMS/RCS transcript extraction from macOS chat.db
- skill creation rollback on batch failure

## Files
- `apple-messages-evidence`

_Importance: 4 · Confidence: 1_
