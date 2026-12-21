---
type: Observation
title: Failed patch to productivity/projects skill
description: Skill edit blocked because the skill is absent from the active profile
resource: agentmemory://observation/obs_ms86u0dp_5cdc2c22f534
tags: ["skill management", "skill patch", "Hermes profiles", "SQLite projects database", "HERMES_PROFILE", "observation"]
timestamp: 2026-07-31T00:12:02.792700+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 3
confidence: 1
---
# Summary

A skill patch was requested to update where the productivity/projects skill stores its SQLite database, adding profile isolation via the HERMES_PROFILE environment variable. The operation failed because the skill does not exist in the active 'ai' profile. This suggests the skill must be listed or created before it can be edited.

## Facts
- Attempted a skill_manage patch on skill 'productivity/projects'.
- Intended change replaced the database path with a per-profile path using HERMES_PROFILE, defaulting to 'default'.
- The patch failed with: Skill 'productivity/projects' not found in active profile 'ai'.
- The error advised using skills_list() to see available skills.

## Concepts
- skill management
- skill patch
- Hermes profiles
- SQLite projects database
- HERMES_PROFILE

_Importance: 3 · Confidence: 1_
