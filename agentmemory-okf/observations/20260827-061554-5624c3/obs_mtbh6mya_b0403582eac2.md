---
type: CommandRun
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage create for personal-finance-csv-analysis in data-science category
resource: agentmemory://observation/obs_mtbh6mya_b0403582eac2
tags: ["skill management", "skill creation constraints", "system prompt budget", "commandrun"]
timestamp: 2026-08-27T12:04:48.920760+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

The user attempted to create a new data-science skill named "personal-finance-csv-analysis" via skill_manage, but creation failed because the description field was 70 characters. The system enforces a strict 60-character budget for skill descriptions in the system prompt, requiring a single sentence that leads with the trigger and ends with a period. Since longer descriptions are truncated to 57 characters plus "...", which destroys the routing signal, all detail must be placed in the skill body rather than the description.

## Facts
- Skill name: personal-finance-csv-analysis
- Category: data-science
- Action: create
- Description was 70 characters, exceeding the 60-character system-prompt budget
- New skill descriptions must be one sentence, trigger first, ending with a period
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- Error instructs to move detail into the skill body instead of the description field

## Concepts
- skill management
- skill creation constraints
- system prompt budget

## Files
- `personal-finance-csv-analysis`

_Importance: 5 · Confidence: 1_
