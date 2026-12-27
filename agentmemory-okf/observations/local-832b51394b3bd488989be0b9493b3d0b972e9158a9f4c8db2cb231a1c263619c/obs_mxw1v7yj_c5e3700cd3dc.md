---
type: CommandRun
title: Listed ~/.hermes directory and read config.yaml header
description: Terminal inspection of the Hermes agent home directory
resource: agentmemory://observation/obs_mxw1v7yj_c5e3700cd3dc
tags: ["Hermes agent configuration", "config backup rotation", "SQLite state databases", "terminal file listing", "Ollama cleanup", "commandrun"]
timestamp: 2026-12-20T16:18:01.099099+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 2
confidence: 1
---
# Summary

A terminal command listed the contents of /home/davec/.hermes and attempted to print the first 100 lines of config.yaml. The captured output reveals a long-lived agent environment with many backup configurations and multiple SQLite databases, but the output was truncated before the config contents appeared. This establishes a baseline of the local agent layout and backup state.

## Facts
- Command ran `ls /home/davec/.hermes/` and printed the first 100 lines of `/home/davec/.hermes/config.yaml`.
- The directory contains many timestamped config backups, including config.yaml.bak-20261217-172705-pre-ollama-cleanup and config.yaml.bak-20261218T120849-unpause-kanban.
- SQLite databases present include kanban.db, state.db, sessions.db, projects.db, response_store.db, and shared-state.db.
- Other top-level entries include skills, plugins, scripts, logs, cron, gateway state files, credentials, secrets, memories, plans, and sessions.
- The captured output was truncated after the directory listing, so the config.yaml contents were not visible in the output.

## Concepts
- Hermes agent configuration
- config backup rotation
- SQLite state databases
- terminal file listing
- Ollama cleanup

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/kanban.db`
- `/home/davec/.hermes/state.db`
- `/home/davec/.hermes/sessions.db`

_Importance: 2 · Confidence: 1_
