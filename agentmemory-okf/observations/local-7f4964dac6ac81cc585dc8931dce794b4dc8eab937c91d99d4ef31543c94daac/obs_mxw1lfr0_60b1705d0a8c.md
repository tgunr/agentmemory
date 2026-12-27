---
type: CommandRun
title: Terminal directory listing and Hermes SQLite schema inspection
description: Post-tool output from project directory and database probe
resource: agentmemory://observation/obs_mxw1lfr0_60b1705d0a8c
tags: ["terminal command execution", "SQLite database schema", "project directory discovery", "Hermes project database", "commandrun"]
timestamp: 2026-12-20T16:10:24.636552+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 4
confidence: 1
---
# Summary

A terminal command inspected candidate project directories and the Hermes projects database. It confirmed /home/davec/Work exists while /home/davec/projects appears absent or empty. The Hermes database contains four project-tracking tables alongside a YAML config and dated backups, indicating project discovery/indexing infrastructure.

## Facts
- Command completed with exit code 0, no error, 186ms duration
- /home/davec/Work exists: drwxr-xr-x, owned by davec, modified Dec 19 05:58
- /home/davec/projects produced no visible listing output
- /home/davec/.hermes/projects.db exists along with backup databases and projects.yaml
- SQLite tables in projects.db: discovered_repos, project_folders, project_meta, projects

## Concepts
- terminal command execution
- SQLite database schema
- project directory discovery
- Hermes project database

## Files
- `/home/davec/Work`
- `/home/davec/.hermes/projects.db`
- `/home/davec/.hermes/projects.yaml`
- `/home/davec/.hermes/projects.db.bak-20261101T051832-predelete`
- `/home/davec/.hermes/projects.db.bak-20261101T052202-zerosess`

_Importance: 4 · Confidence: 1_
