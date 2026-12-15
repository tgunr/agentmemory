---
type: file_edit
title: Update projects skill database path
description: Migrating hardcoded DB path to profile-based path in SKILL.md
resource: agentmemory://observation/obs_ms86uqv0_1b137fdd7bea
tags: ["environment variables", "SQLite", "profile management", "shell scripting", "file_edit"]
timestamp: 2026-07-31T00:12:37.112710+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 5
confidence: 1
---
# Summary

The 'projects' skill was patched to support multi-profile environments. Instead of using a single global database, it now uses a profile-specific SQLite database path determined by the HERMES_PROFILE environment variable.

## Facts
- Old database path: ~/.hermes/projects.db
- New database path: ~/.hermes/profiles/${HERMES_PROFILE:-default}/projects.db
- The update introduces a PROJDB variable to handle profile-specific project databases via the HERMES_PROFILE environment variable.

## Concepts
- environment variables
- SQLite
- profile management
- shell scripting

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
