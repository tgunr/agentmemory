---
type: CommandRun
title: Skill creation failed due to description length limit
description: skill_manage action=create for personal-finance-csv-analysis
resource: agentmemory://observation/obs_mtbh6d43_7191dec125d3
tags: ["skill management", "skill creation", "data-science", "personal finance CSV analysis", "system-prompt budget", "commandrun"]
timestamp: 2026-08-27T12:04:36.185511+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

Attempted to create a personal-finance-csv-analysis skill in the data-science category, but creation was rejected because the 110-character description exceeded the 60-character system-prompt budget. The system requires short, trigger-first descriptions ending in a period, with all detail moved into the skill body. This defines the constraint for future skill creation in this environment.

## Facts
- Tool skill_manage called with action create, category data-science, name personal-finance-csv-analysis
- Creation failed: description was 110 chars, exceeding the 60-char system-prompt budget for new skills
- System requires descriptions to be one sentence, trigger first, ending with a period
- Skill index truncates descriptions over the limit to 57 chars + "...", destroying the routing signal
- Error instructs to move detail into the skill body instead of the description field
- Skill body contained workflow steps, pitfalls, markdown table guidance, and refresh.py entrypoint pattern

## Concepts
- skill management
- skill creation
- data-science
- personal finance CSV analysis
- system-prompt budget

## Files
- `personal-finance-csv-analysis`

_Importance: 5 · Confidence: 1_
