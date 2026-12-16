---
type: Error
title: Skill creation failed: description too long
description: Attempted to create 'api-access' skill in 'integrations' category
resource: agentmemory://observation/obs_mthh530e_91b9cd07c789
tags: ["skill management", "routing signal", "description truncation", "error"]
timestamp: 2026-08-31T16:50:13.496023+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The attempt to create a new integration skill 'api-access' failed because the description was too long. The system requires a concise, single-sentence description under 60 characters to ensure effective routing by the agent's index.

## Facts
- Skill name: api-access
- Error: Description (124 chars) exceeds the 60-character system-prompt budget.
- Constraint: Skill descriptions are truncated to 57 chars + '...', which ruins routing.
- Requirement: Descriptions must be one sentence, trigger-first, and end with a period.

## Concepts
- skill management
- routing signal
- description truncation

_Importance: 5 · Confidence: 1_
