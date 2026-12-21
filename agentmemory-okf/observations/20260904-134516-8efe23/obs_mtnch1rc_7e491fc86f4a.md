---
type: CommandRun
title: Skill create rejected: description exceeds 60-char system-prompt budget
description: skill_manage create operation on 'song-reverse-engineering' rolled back
resource: agentmemory://observation/obs_mtnch1rc_7e491fc86f4a
tags: ["skill management", "system prompt budget", "description length limit", "commandrun"]
timestamp: 2026-09-04T19:26:10.725361+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected a create operation because the YAML description field (147 chars) exceeded the 60-character limit required for the system-prompt routing budget. The entire batch was rolled back with no skills created. The fix is to shorten the description to one sentence under 60 chars and place the detailed pipeline information in the skill body content.

## Facts
- skill_manage create action for category 'media', name 'song-reverse-engineering' failed
- Description field was 147 characters; system-prompt budget allows max 60 characters (one sentence, trigger first, ends with period)
- Skill index truncates descriptions over 60 chars to 57 chars + '...', destroying routing signal
- Batch aborted; all touched skills rolled back; completed_before_failure: 0
- Error instructs to move detail into the skill body instead of the description field

## Concepts
- skill management
- system prompt budget
- description length limit

## Files
- `references/analysis-recipes.md`
- `scripts/stems_to_midi.py`

_Importance: 5 · Confidence: 1_
