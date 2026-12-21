---
type: Error
title: Skill patch failed: productivity/projects not found
description: Attempted to make sidebar SQLite DB connection per-profile
resource: agentmemory://observation/obs_ms86tzen_d73a03c55a73
tags: ["skill_manage", "skill patch", "skills_list", "per-profile configuration", "SQLite connection", "HERMES_PROFILE", "active profile", "error"]
timestamp: 2026-07-31T00:12:01.531039+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 2
confidence: 1
---
# Summary

The agent tried to update the productivity/projects skill so the sidebar database connection follows the active profile instead of being global. The patch failed because the skill is absent from the active profile, so the intended change was not applied.

## Facts
- skill_manage patch was attempted for skill name 'productivity/projects'.
- The old code connected to a global SQLite DB at ~/.hermes/projects.db.
- The intended new code would connect under ~/.hermes/profiles using os.environ.get('HERMES_PROFILE') or 'default', then projects.db.
- The patch failed because skill 'productivity/projects' was not found in active profile 'ai'.
- The error suggests using skills_list() to see available skills.

## Concepts
- skill_manage
- skill patch
- skills_list
- per-profile configuration
- SQLite connection
- HERMES_PROFILE
- active profile

_Importance: 2 · Confidence: 1_
