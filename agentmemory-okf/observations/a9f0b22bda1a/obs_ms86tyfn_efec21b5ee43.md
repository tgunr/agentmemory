---
type: Error
title: Skill patch failed: productivity/projects not found
description: skill_manage patch on active profile 'ai'
resource: agentmemory://observation/obs_ms86tyfn_efec21b5ee43
tags: ["skill management", "profile-scoped database", "Hermes CLI sidebar projects DB", "error"]
timestamp: 2026-07-31T00:12:00.270640+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 2
confidence: 1
---
# Summary

The agent attempted to patch the 'productivity/projects' skill documentation via skill_manage, but the operation failed because that skill does not exist in the active profile 'ai'. The patch would have clarified that the Desktop sidebar reads the profile-scoped projects database at $HERMES_HOME/projects.db rather than a bare global ~/.hermes/projects.db, and provided cleanup commands for orphaned rows.

## Facts
- Tool: skill_manage with action "patch" targeting skill "productivity/projects"
- Active profile: "ai"
- Error: "Skill 'productivity/projects' not found in active profile 'ai'. Use skills_list() to see available skills."
- Success: false
- Patch intended to correct documentation that Desktop sidebar reads profile-scoped $HERMES_HOME/projects.db, not bare ~/.hermes/projects.db
- Suggested cleanup: delete orphan rows from bare global DB if they were accidentally written there

## Concepts
- skill management
- profile-scoped database
- Hermes CLI sidebar projects DB

_Importance: 2 · Confidence: 1_
