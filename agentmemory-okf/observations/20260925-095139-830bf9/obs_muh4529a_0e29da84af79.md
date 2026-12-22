---
type: CommandRun
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create action for macos-quicklook skill aborted due to description length constraint
resource: agentmemory://observation/obs_muh4529a_0e29da84af79
tags: ["skill management", "description length constraint", "macOS Quick Look", "batch rollback", "commandrun"]
timestamp: 2026-09-25T15:25:59.850978+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 4
confidence: 1
---
# Summary

A skill_manage create operation for a macOS Quick Look troubleshooting skill failed because its description string was 62 characters, exceeding the 60-character system-prompt budget. The entire batch was rolled back with zero skills completed. The constraint requires descriptions to be one sentence, trigger-first, ending with a period, and any excess is truncated to 57 chars plus ellipsis in the skill index, which breaks routing. The fix is to shorten the description and move explanatory detail into the skill body.

## Facts
- Tool: skill_manage, action: create, category: macos
- Skill name: macos-quicklook, version: 1.0.0
- Description provided: 'Fix Quick Look preview conflicts and plugin precedence issues.' (62 chars)
- System limit: new skill descriptions must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Index truncation: descriptions longer than limit are cut to 57 chars + '...', destroying routing signal
- Error: batch aborted, all touched skills rolled back, completed_before_failure: 0
- Required fix: move detail into skill body, shorten description to 60 chars or fewer

## Concepts
- skill management
- description length constraint
- macOS Quick Look
- batch rollback

## Files
- `skill:macos-quicklook`

_Importance: 4 · Confidence: 1_
