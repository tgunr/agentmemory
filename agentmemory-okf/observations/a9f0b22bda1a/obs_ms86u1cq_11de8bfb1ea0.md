---
type: Error
title: Skill patch failed: productivity/projects not found
description: Attempted to patch skill 'productivity/projects' in active profile 'ai' but the skill does not exist there
resource: agentmemory://observation/obs_ms86u1cq_11de8bfb1ea0
tags: ["skill management (skill_manage patch)", "Hermes profiles and HERMES_HOME", "per-profile SQLite projects.db vs global DB", "sidebar project registration", "error"]
timestamp: 2026-07-31T00:12:04.051897+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 5
confidence: 1
---
# Summary

An attempt to patch the 'productivity/projects' skill failed because that skill is not installed in the active profile 'ai'. The patch content concerned fixing the sidebar database path to be per-profile rather than global. To proceed, the skill must first be created, copied into the profile, or located via skills_list().

## Facts
- skill_manage action=patch for skill 'productivity/projects' failed with error: Skill 'productivity/projects' not found in active profile 'ai'.
- The intended patch target string was the sidebar DB path note: it should read $HERMES_HOME/projects.db with HERMES_HOME = ~/.hermes/profiles/<name>, and instruct targeting ~/.hermes/profiles/${HERMES_PROFILE}/projects.db; rows in the bare ~/.hermes/projects.db are orphans and should be deleted.
- The patch old_string included a line pointing to find ~/.hermes/profiles -path '*/productivity/projects/scripts/projects.py' and the heading "#### Sidebar vs. YAML visibility".
- No file was modified because the skill lookup failed; the active profile is 'ai'.

## Concepts
- skill management (skill_manage patch)
- Hermes profiles and HERMES_HOME
- per-profile SQLite projects.db vs global DB
- sidebar project registration

## Files
- `~/.hermes/profiles/ai`
- `~/.hermes/profiles/<name>/productivity/projects/scripts/projects.py`
- `~/.hermes/profiles/${HERMES_PROFILE}/projects.db`
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
