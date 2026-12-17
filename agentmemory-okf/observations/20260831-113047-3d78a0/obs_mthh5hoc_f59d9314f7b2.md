---
type: Error
title: Skill creation failed: description too long
description: Attempting to create 'api-access' integration skill
resource: agentmemory://observation/obs_mthh5hoc_f59d9314f7b2
tags: ["skill management", "system prompt constraints", "API authentication", "api-access", "error"]
timestamp: 2026-08-31T16:50:32.503416+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The attempt to create the 'api-access' skill failed because the provided description was 66 characters long. The system requires descriptions under 60 characters to ensure the skill index doesn't truncate the routing signal.

## Facts
- Action: skill_manage create
- Target skill name: api-access
- Error: Description exceeds the 60-character system-prompt budget
- Constraint: Skill descriptions must be a single sentence, start with a trigger, and end with a period to avoid truncation in the skill index

## Concepts
- skill management
- system prompt constraints
- API authentication
- api-access

_Importance: 5 · Confidence: 1_
