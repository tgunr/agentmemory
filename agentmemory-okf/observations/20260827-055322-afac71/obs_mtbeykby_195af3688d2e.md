---
type: Error
title: Skill 'tq-serve-debug' not found
description: skill_view lookup failed for nonexistent skill
resource: agentmemory://observation/obs_mtbeykby_195af3688d2e
tags: ["skill lookup", "skill management", "skill_view", "error"]
timestamp: 2026-08-27T11:02:33.065625+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 2
confidence: 1
---
# Summary

The agent attempted to view a skill named 'tq-serve-debug', but the skill does not exist in the system. The error response included the full list of available skills and a hint to use skills_list, suggesting either a typo in the skill name or that the skill needs to be created first.

## Facts
- Tool skill_view called with name "tq-serve-debug"
- Result: success false, error "Skill 'tq-serve-debug' not found."
- 20 available skills returned, including hermes-service-debugging, profile-management, opencode-config, dogfood, and others
- Hint provided: Use skills_list to see all available skills

## Concepts
- skill lookup
- skill management
- skill_view

_Importance: 2 · Confidence: 1_
