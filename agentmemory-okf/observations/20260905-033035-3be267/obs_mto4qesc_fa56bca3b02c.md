---
type: Error
title: Skill creation failed: git-workflows description exceeds 60-char limit
description: skill_manage create operation rolled back due to description length constraint
resource: agentmemory://observation/obs_mto4qesc_fa56bca3b02c
tags: ["skill management", "system-prompt budget", "skill description length constraint", "error"]
timestamp: 2026-09-05T08:37:16.759012+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 4
confidence: 1
---
# Summary

A skill_manage create operation for the git-workflows skill failed because its 129-character description exceeded the 60-character system-prompt budget. The system requires new skill descriptions to be a single sentence starting with the trigger and ending with a period; longer descriptions are truncated to 57 chars plus ellipsis, which destroys routing signal. The entire batch was rolled back with zero skills completed.

## Facts
- Skill name: git-workflows, category: software-development
- Description was 129 chars, exceeding the 60-char system-prompt budget
- New skill descriptions must be one sentence, trigger first, ending with a period
- Skill index truncates long descriptions to 57 chars + "...", destroying routing signal
- Operation failed at index 0; all touched skills rolled back, 0 completed before failure
- Guidance: move detail into the skill body instead of the description field

## Concepts
- skill management
- system-prompt budget
- skill description length constraint

## Files
- `references/merge-conflict-resolution.md`

_Importance: 4 · Confidence: 1_
