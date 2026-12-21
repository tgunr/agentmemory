---
type: CommandRun
title: Git diff shows discovered_repos scoped by active profile
description: Commit 9aae281915 in hermes_cli/projects_db.py
resource: agentmemory://observation/obs_mxm3y5wv_56f5c0af6dd6
tags: ["database schema migration", "profile-scoped data isolation", "SQLite ALTER TABLE ADD COLUMN", "hermes_cli/projects_db.py", "commandrun"]
timestamp: 2026-12-13T17:18:35.887836+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 6
confidence: 1
---
# Summary

A git show command displayed commit 9aae281915, which modifies hermes_cli/projects_db.py to scope discovered_repos rows by active profile. The change adds a profile column with default 'default', a new _active_profile() function, and updates record_discovered_repos and clear operations to filter by profile, fixing cross-profile repo leakage (issue #58215).

## Facts
- Commit 9aae2819152bb550e1d8ec535c03add73bd60962 by Dave Carlton, dated Fri Oct 30 2026
- Added `profile TEXT NOT NULL DEFAULT 'default'` column to `discovered_repos` table
- Added migration via `_add_column_if_missing(conn, "discovered_repos", "profile", "TEXT NOT NULL DEFAULT 'default'")`
- Added `_active_profile()` helper reading from `hermes_cli.profiles.get_active_profile_name()`
- `record_discovered_repos` now accepts `profile` parameter defaulting to active profile
- Replace-scan now deletes only `WHERE profile = ?` instead of all rows
- INSERT statements now include the profile column
- Purpose: prevent discovered repos from one profile's gateway leaking into another profile's sidebar

## Concepts
- database schema migration
- profile-scoped data isolation
- SQLite ALTER TABLE ADD COLUMN
- hermes_cli/projects_db.py

## Files
- `hermes_cli/projects_db.py`

_Importance: 6 · Confidence: 1_
