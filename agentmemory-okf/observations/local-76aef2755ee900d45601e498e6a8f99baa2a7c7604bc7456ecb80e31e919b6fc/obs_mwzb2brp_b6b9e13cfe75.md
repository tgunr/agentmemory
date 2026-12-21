---
type: CommandRun
title: Set /Volumes/design as primary project folder
description: SQLite update to ~/.hermes/projects.db for project p_57da9a23
resource: agentmemory://observation/obs_mwzb2brp_b6b9e13cfe75
tags: ["SQLite", "project_folders table", "primary project folder configuration", "commandrun"]
timestamp: 2026-11-27T18:19:05.365217+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 5
confidence: 1
---
# Summary

Executed SQLite statements against ~/.hermes/projects.db to remove the old iCloud folder row and mark /Volumes/design as the primary folder. The verification query confirmed that project p_57da9a23 now has /Volumes/design with is_primary set to 1.

## Facts
- terminal command completed with exit code 0 and no error
- deleted project_folders row with rowid 33, the old iCloud folder entry
- updated project_folders row with rowid 34 to set is_primary = 1
- verification query for project_id p_57da9a23 returned p_57da9a23|/Volumes/design|1
- database used was ~/.hermes/projects.db

## Concepts
- SQLite
- project_folders table
- primary project folder configuration

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
