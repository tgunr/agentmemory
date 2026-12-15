---
type: file_edit
title: Update projects skill to use profile-based database path
description: Patching SKILL.md for the 'projects' skill
resource: agentmemory://observation/obs_ms86upyg_d0da9dff73c4
tags: ["environment variables", "SQLite", "multi-tenancy", "shell scripting", "profile management", "file_edit"]
timestamp: 2026-07-31T00:12:35.938613+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 6
confidence: 1
---
# Summary

The 'projects' skill was updated to support multi-profile environments. Instead of a global database, it now uses a path that defaults to a 'default' profile directory based on the HERMES_PROFILE environment variable.

## Facts
- Database path changed from hardcoded ~/.hermes/projects.db to ~/.hermes/profiles/${HERMES_PROFILE:-default}/projects.db
- Uses a shell variable PROJDB to facilitate profile-based project management
- Maintains existing SQLite query logic for project search and folder retrieval

## Concepts
- environment variables
- SQLite
- multi-tenancy
- shell scripting
- profile management

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
