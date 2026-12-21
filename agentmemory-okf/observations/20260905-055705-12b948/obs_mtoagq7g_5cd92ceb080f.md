---
type: Error
title: Skill create failed: description exceeds 60-char budget
description: skill_manage create on 'hermes-preview-widgets' category creative
resource: agentmemory://observation/obs_mtoagq7g_5cd92ceb080f
tags: ["skill management", "skill description length limit", "hermes preview widget", "skill index routing signal", "error"]
timestamp: 2026-09-05T11:17:42.690991+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 4
confidence: 1
---
# Summary

An attempt to create the hermes-preview-widgets skill via skill_manage failed because its description field was 102 characters, exceeding the 60-character system-prompt budget for new skills. The error instructs to move detail into the skill body and keep the description as a single short sentence. The entire batch was rolled back with zero completions.

## Facts
- Skill name: hermes-preview-widgets
- Description was 102 chars; system limit is 60 chars (one sentence, trigger first, ends with period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- Error: batch aborted, all touched skills rolled back
- Completed before failure: 0
- Failed index: 0

## Concepts
- skill management
- skill description length limit
- hermes preview widget
- skill index routing signal

## Files
- `/tmp`

_Importance: 4 · Confidence: 1_
