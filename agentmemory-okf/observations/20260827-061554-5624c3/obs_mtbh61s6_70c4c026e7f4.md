---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create action for personal-finance-csv-analysis in data-science category
resource: agentmemory://observation/obs_mtbh61s6_70c4c026e7f4
tags: ["skill management", "skill creation constraints", "system prompt budget", "data-science", "error"]
timestamp: 2026-08-27T12:04:21.505463+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

Attempted to create a personal-finance-csv-analysis skill in the data-science category with a detailed YAML frontmatter description (436 chars). The creation failed because the system enforces a 60-character budget on the skill description field used for routing. The error instructs to keep the description as a single trigger-first sentence and move all detailed workflow content into the skill body.

## Facts
- Skill name: personal-finance-csv-analysis
- Category: data-science
- Description field was 436 characters, exceeding the 60-character system-prompt budget
- Error: new skill descriptions must be one sentence, trigger-first, ending with a period
- Longer descriptions are truncated to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body instead of the description field
- Skill creation returned success: false

## Concepts
- skill management
- skill creation constraints
- system prompt budget
- data-science

_Importance: 5 · Confidence: 1_
