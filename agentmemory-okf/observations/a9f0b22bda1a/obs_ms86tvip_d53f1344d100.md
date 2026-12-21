---
type: Error
title: Skill patch failed: 'productivity/projects' not found in profile 'ai'
description: Attempted to update SQLite path in project_folders insert snippet to use per-profile DB
resource: agentmemory://observation/obs_ms86tvip_d53f1344d100
tags: ["skill_manage patch", "Hermes profile scoping", "SQLite INSERT OR REPLACE", "per-profile database path", "skill not found error", "error"]
timestamp: 2026-07-31T00:11:56.494204+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 4
confidence: 1
---
# Summary

A skill patch targeting "productivity/projects" failed because the skill does not exist in the active profile 'ai'. The patch would have changed a raw sqlite3 insert into project_folders to use a profile-scoped database path via the PROJDB variable and HERMES_PROFILE fallback, improving per-profile data isolation. Recovery requires listing available skills, confirming the correct skill name/profile, or creating the skill before reapplying the change.

## Facts
- Action: skill_manage patch on skill name "productivity/projects"
- Result: success=false, error "Skill 'productivity/projects' not found in active profile 'ai'. Use skills_list() to see available skills."
- Active profile is 'ai', so skills are resolved under that profile's namespace
- Intended new_string introduces PROJDB=~/.hermes/profiles/${HERMES_PROFILE:-default}/projects.db and TIMESTAMP=$(date +%s)
- Intended new_string parameterizes sqlite3 "$PROJDB" instead of hardcoded ~/.hermes/projects.db
- old_string referenced sqlite3 ~/.hermes/projects.db with INSERT OR REPLACE INTO project_folders (project_id, path, label, is_primary, added_at)
- Rationale: per-profile database isolation instead of a single shared global projects.db

## Concepts
- skill_manage patch
- Hermes profile scoping
- SQLite INSERT OR REPLACE
- per-profile database path
- skill not found error

## Files
- `~/.hermes/profiles/${HERMES_PROFILE:-default}/projects.db`
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
