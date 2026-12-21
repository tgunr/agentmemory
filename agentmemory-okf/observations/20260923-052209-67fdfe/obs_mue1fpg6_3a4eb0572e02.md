---
type: CommandRun
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create operation for 'browser-authentication' skill aborted
resource: agentmemory://observation/obs_mue1fpg6_3a4eb0572e02
tags: ["skill management", "system prompt budget", "skill description length constraint", "browser authentication", "commandrun"]
timestamp: 2026-09-23T11:46:59.092800+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 5
confidence: 1
---
# Summary

An attempt to create a browser-authentication skill via skill_manage failed because its description was 80 characters, exceeding the 60-character system-prompt budget. The entire batch was rolled back with no skills created. The error instructs to move detail into the skill body and use a one-sentence, trigger-first description ending with a period.

## Facts
- Tool: skill_manage, action: create, category: web, skill name: browser-authentication
- Description was 80 characters; new skills must fit within a 60-character system-prompt budget
- Required description format: one sentence, trigger first, ends with a period
- Skill index truncates descriptions longer than limit to 57 chars + "...", destroying routing signal
- Error: batch aborted, all touched skills rolled back; completed_before_failure: 0
- Failed at operations[0], failed_index: 0

## Concepts
- skill management
- system prompt budget
- skill description length constraint
- browser authentication

## Files
- `skill_manage`

_Importance: 5 · Confidence: 1_
