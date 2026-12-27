---
type: CommandRun
title: SQLite inspection of Hermes projects.db returned empty results
description: Terminal command queried projects.db and searched for 'davec' entries across Hermes databases
resource: agentmemory://observation/obs_mtf5b4y7_bca265635c12
tags: ["SQLite database", "Hermes app", "project_folders", "blob_storage", "localStorage", "commandrun"]
timestamp: 2026-08-30T01:43:28.204684+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to inspect Hermes-related SQLite databases to locate project entries referencing 'davec' or 'Home'. The projects.db table was empty (0 rows) and no matching records were found across searched databases. The command failed with exit code 255 before completing checks of blob_storage and Local Storage directories.

## Facts
- Command targeted /Users/davec/jo/projects.db and searched for projects.db files under /Users/davec with maxdepth 5
- SELECT count(*) FROM projects returned 0 rows; full table dump produced no data
- Grep loop for name/slug/primary_path matches ('davec', 'Home', '/Volumes/davec') found no HIT entries
- Command exited with code 255, halting before blob_storage and Local Storage inspection steps
- Working directory was /Users/davec/.hermes

## Concepts
- SQLite database
- Hermes app
- project_folders
- blob_storage
- localStorage

## Files
- `/Users/davec/jo/projects.db`
- `/Users/davec/.hermes`
- `~/Library/Application Support/Hermes/blob_storage/`

_Importance: 3 · Confidence: 1_
