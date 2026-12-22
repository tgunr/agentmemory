---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: api-key-testing skill blocked by skill_manage tool
resource: agentmemory://observation/obs_mthib7f7_94b0ccb4813e
tags: ["skill management", "YAML frontmatter", "description length constraint", "system prompt budget", "error"]
timestamp: 2026-08-31T17:22:58.769158+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the "api-key-testing" skill because its YAML description field was 71 characters, exceeding the 60-character system-prompt budget. The description must be a single sentence starting with the trigger word and ending with a period; longer descriptions are truncated to 57 chars plus ellipsis, which destroys routing signal. The user must shorten the description and relocate explanatory detail into the skill body markdown.

## Facts
- Skill name: api-key-testing
- Action attempted: create via skill_manage
- Error: description is 71 chars; system-prompt budget is 60 chars
- Skill index truncates long descriptions to 57 chars + "...", destroying routing signal
- Description must be one sentence, trigger first, ending with a period
- Required fix: shorten description and move detail into skill body

## Concepts
- skill management
- YAML frontmatter
- description length constraint
- system prompt budget

_Importance: 5 · Confidence: 1_
