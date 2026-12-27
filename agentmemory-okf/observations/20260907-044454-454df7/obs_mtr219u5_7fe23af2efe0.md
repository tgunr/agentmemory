---
type: Error
title: Skill 'apple' not found
description: skill_view lookup failed for name 'apple'
resource: agentmemory://observation/obs_mtr219u5_7fe23af2efe0
tags: ["skill lookup", "skill discovery", "skill_view", "error"]
timestamp: 2026-09-07T09:45:03.242951+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

The agent attempted to view a skill named "apple" via skill_view, but the skill does not exist. The response listed available skills and suggested using skills_list for discovery; Apple-adjacent skills like apple-mail and apple-notes exist instead.

## Facts
- skill_view was called with name "apple"
- Error returned: "Skill 'apple' not found."
- System hinted to use skills_list to see all available skills
- Apple-related skills available: apple-mail, apple-notes, bettertouchtool

## Concepts
- skill lookup
- skill discovery
- skill_view

_Importance: 2 · Confidence: 1_
