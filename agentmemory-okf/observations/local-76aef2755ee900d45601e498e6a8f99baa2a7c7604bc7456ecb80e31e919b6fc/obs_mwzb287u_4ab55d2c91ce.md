---
type: CommandRun
title: Query project_folders for Designs project
description: SQLite lookup for p_57da9a23
resource: agentmemory://observation/obs_mwzb287u_4ab55d2c91ce
tags: ["SQLite", "project_folders", "iCloud path", "mounted volume", "commandrun"]
timestamp: 2026-11-27T18:19:00.762126+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 2
confidence: 1
---
# Summary

A terminal SQLite query checked existing project folder registrations for the Designs project p_57da9a23. It found a primary iCloud/Designs directory and a secondary /Volumes/design mount, which can guide folder selection or deduplication.

## Facts
- Query selected rowid, project_id, path, label, and is_primary from project_folders WHERE project_id = 'p_57da9a23'.
- Returned 2 entries: rowid 33 path /Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design with empty label and is_primary=1.
- Returned rowid 34 path /Volumes/design with empty label and is_primary=0.
- Command exited 0 with no error.

## Concepts
- SQLite
- project_folders
- iCloud path
- mounted volume

## Files
- `~/.hermes/projects.db`
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design`
- `/Volumes/design`

_Importance: 2 · Confidence: 1_
