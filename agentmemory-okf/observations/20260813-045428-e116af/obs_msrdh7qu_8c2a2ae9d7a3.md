---
type: Error
title: Skill patch failed: Missing prior read
description: Attempted to update service-debugging skill documentation
resource: agentmemory://observation/obs_msrdh7qu_8c2a2ae9d7a3
tags: ["read-before-write pattern", "skill management", "service debugging", "error"]
timestamp: 2026-08-13T10:25:40.455252+00:00
source: agentmemory
session_id: 20260813_045428_e116af
importance: 3
confidence: 1
---
# Summary

The attempt to update the 'service-debugging' skill documentation with new reference files failed. The system enforces a read-before-write policy to ensure the agent is working with the most current state of the skill files.

## Facts
- Action: skill_manage patch on 'service-debugging'
- Error: Refusing background curator patch because SKILL.md was not loaded in this turn
- Requirement: Must call skill_view(name) before attempting a write/patch

## Concepts
- read-before-write pattern
- skill management
- service debugging

## Files
- `service-debugging/SKILL.md`

_Importance: 3 · Confidence: 1_
