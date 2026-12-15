---
type: file_edit
title: Update projects skill database path
description: Patching SKILL.md to support profile-specific databases
resource: agentmemory://observation/obs_ms86usod_c66e41b4a057
tags: ["environment variable expansion", "sqlite3", "multi-profile support", "shell scripting", "file_edit"]
timestamp: 2026-07-31T00:12:39.466745+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 6
confidence: 1
---
# Summary

The 'projects' skill was updated to support multi-tenancy or multiple user profiles. Instead of a global database, it now looks for a sqlite3 database within a profile-specific directory controlled by the HERMES_PROFILE environment variable.

## Facts
- Database path updated from hardcoded ~/.hermes/projects.db to a profile-based path
- New path uses PROJDB=~/.hermes/profiles/${HERMES_PROFILE:-default}/projects.db
- Uses shell parameter expansion to default to 'default' profile if HERMES_PROFILE is unset

## Concepts
- environment variable expansion
- sqlite3
- multi-profile support
- shell scripting

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
