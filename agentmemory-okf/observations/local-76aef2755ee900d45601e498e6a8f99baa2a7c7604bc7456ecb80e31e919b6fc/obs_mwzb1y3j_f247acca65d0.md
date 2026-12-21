---
type: CommandRun
title: Confirmed Designs project still points to iCloud path
description: sqlite3 query on ~/.hermes/projects.db after rsync
resource: agentmemory://observation/obs_mwzb1y3j_f247acca65d0
tags: ["sqlite3 query", "project registry", "iCloud Drive path", "rsync verification", "commandrun"]
timestamp: 2026-11-27T18:18:47.647280+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 3
confidence: 1
---
# Summary

The agent ran a read-only sqlite3 query to verify that the 'designs' project's registered primary_path still points at the iCloud Drive location (/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design) rather than a local path. The query succeeded and confirmed the registry was unchanged by the earlier rsync. This validates that the file sync operation was non-destructive to Hermes project metadata.

## Facts
- Ran sqlite3 query: SELECT id, slug, primary_path FROM projects WHERE slug='designs' against ~/.hermes/projects.db
- Result: id=p_57da9a23, slug=designs, primary_path=/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design
- Exit code 0, no error; duration 206ms
- Purpose was to verify the preceding rsync did not alter the project registry entry

## Concepts
- sqlite3 query
- project registry
- iCloud Drive path
- rsync verification

## Files
- `~/.hermes/projects.db`
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design`

_Importance: 3 · Confidence: 1_
