---
type: Error
title: Skill patch failed: productivity/projects not found in profile 'ai'
description: Attempt to patch Hermes Desktop Projects sidebar docs aborted
resource: agentmemory://observation/obs_ms86ttrw_1e82324b92c5
tags: ["skill_manage patch failure", "per-profile storage resolution", "get_hermes_home()", "HERMES_HOME profile paths", "Hermes Desktop Projects sidebar", "error"]
timestamp: 2026-07-31T00:11:54.230657+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 5
confidence: 1
---
# Summary

The agent tried to patch the skill "productivity/projects" to correct a documentation error claiming the Hermes Desktop Projects sidebar reads a global ~/.hermes/projects.db. The patch failed because that skill does not exist in the active profile 'ai', so the corrected per-profile storage explanation ($HERMES_HOME/projects.db via get_hermes_home()) was never written. The skill name or profile must be resolved via skills_list() before retrying.

## Facts
- skill_manage action=patch on skill name "productivity/projects" returned success: false
- Error: "Skill 'productivity/projects' not found in active profile 'ai'. Use skills_list() to see available skills."
- Active profile at time of call is 'ai'
- Intended edit corrected the docs to state the Projects sidebar uses a per-profile SQLite DB at $HERMES_HOME/projects.db resolved via get_hermes_home(), e.g. ~/.hermes/profiles/<name>/projects.db when a profile is active
- Intended edit clarified that bare ~/.hermes/projects.db only applies to the legacy default-profile case and is NOT what a named profile's sidebar reads
- old_string described the DB as "~/.hermes/projects.db (global, not per-profile)"

## Concepts
- skill_manage patch failure
- per-profile storage resolution
- get_hermes_home()
- HERMES_HOME profile paths
- Hermes Desktop Projects sidebar

## Files
- `~/.hermes/projects.db`
- `~/.hermes/profiles/<name>/projects.db`

_Importance: 5 · Confidence: 1_
