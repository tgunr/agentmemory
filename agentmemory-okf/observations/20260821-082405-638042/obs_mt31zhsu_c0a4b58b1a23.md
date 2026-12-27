---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage create discord-verification
resource: agentmemory://observation/obs_mt31zhsu_c0a4b58b1a23
tags: ["skill management", "system prompt budget", "description length constraint", "skill routing signal", "error"]
timestamp: 2026-08-21T14:37:12.026350+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the "discord-verification" skill because its description field was 80 characters, exceeding the 60-character system-prompt budget. The system requires descriptions to be a single sentence starting with the trigger and ending with a period; longer text is truncated to 57 chars plus "...", which breaks routing. All explanatory detail must live in the skill body instead.

## Facts
- Skill name: discord-verification, category: social-media
- Error: description is 80 chars; new skills must fit 60-char system-prompt budget
- Description must be one sentence, trigger first, ends with a period
- Skill index truncates descriptions over 57 chars to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body instead of the description

## Concepts
- skill management
- system prompt budget
- description length constraint
- skill routing signal

## Files
- `references/firepass.md`

_Importance: 5 · Confidence: 1_
