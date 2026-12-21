---
type: CommandRun
title: Repoint Designs project to /Volumes/design in Hermes DB
description: Ran sqlite3 UPDATE against ~/.hermes/projects.db
resource: agentmemory://observation/obs_mwzb24t0_2f08a97a744e
tags: ["sqlite3", "database path repointing", "UNIQUE constraint", "commandrun"]
timestamp: 2026-11-27T18:18:56.340585+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 5
confidence: 1
---
# Summary

The agent executed sqlite3 statements to repoint the Designs project to /Volumes/design. The project_folders UPDATE violated a UNIQUE constraint because the same project_id/path pair already existed, but the command exited 0 and the verification query confirms primary_path is now /Volumes/design.

## Facts
- Database: ~/.hermes/projects.db
- Project: id=p_57da9a23, slug=designs, name=Designs
- Target path set: /Volumes/design
- Tables updated: projects (primary_path) and project_folders (path where is_primary=1)
- project_folders UPDATE hit UNIQUE constraint failure on (project_id, path), exit_code still 0
- Verification SELECT returned: p_57da9a23|designs|Designs|/Volumes/design

## Concepts
- sqlite3
- database path repointing
- UNIQUE constraint

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
