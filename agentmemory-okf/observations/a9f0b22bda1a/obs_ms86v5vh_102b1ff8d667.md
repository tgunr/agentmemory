---
type: file_edit
title: Update project database path logic
description: Modifying SKILL.md in 'projects' skill
resource: agentmemory://observation/obs_ms86v5vh_102b1ff8d667
tags: ["environment variables", "file system paths", "multi-tenancy", "profile management", "file_edit"]
timestamp: 2026-07-31T00:12:56.570087+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 6
confidence: 1
---
# Summary

The database location for the projects skill was updated to support profile-based isolation. This allows users to switch between different project sets using the HERMES_PROFILE environment variable.

## Facts
- Database path changed from a static ~/.hermes/projects.db
- New path uses an environment variable HERMES_PROFILE to support multiple profiles
- Default profile is 'default' if HERMES_PROFILE is not set
- Path constructed using Path.home() / '.hermes' / 'profiles' / [profile] / 'projects.db'

## Concepts
- environment variables
- file system paths
- multi-tenancy
- profile management

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
