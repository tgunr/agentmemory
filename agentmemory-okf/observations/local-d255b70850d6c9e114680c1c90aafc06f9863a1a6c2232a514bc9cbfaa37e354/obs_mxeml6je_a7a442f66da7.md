---
type: CommandRun
title: List Hermes environment files and directory contents
description: Ran terminal command to inspect ~/.hermes/ .env files and directory listing
resource: agentmemory://observation/obs_mxeml6je_a7a442f66da7
tags: ["environment variables", "dotfiles configuration", "Hermes application directory", "commandrun"]
timestamp: 2026-12-08T11:38:13.466846+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

An exploratory terminal command inspected the ~/.hermes/ directory for environment files and searched for "voip" references in .env. Several .env and backup files were found, but no "voip" matches exist in the main .env file. The directory listing reveals a large application directory with configs, databases, caches, and backups.

## Facts
- Command executed: ls -la ~/.hermes/*.env ~/.hermes/.env* 2>/dev/null; echo "---"; grep -il "voip" ~/.hermes/.env 2>/dev/null; echo "---"; ls ~/.hermes/ 2>/dev/null
- Multiple .env files exist: .env (26424 bytes), .env.bak-20260930T103115Z, .env.bak-20261022-090222, .env.bak-20261023T122922Z, .env.bak-20261125T155850Z, and .env.lock (0 bytes)
- grep -il "voip" ~/.hermes/.env returned no matches
- ~/.hermes/ contains config.yaml, auth.json, gateway, sessions.db, projects.db, kanban.db, models, plugins, scripts, and many backup files

## Concepts
- environment variables
- dotfiles configuration
- Hermes application directory

## Files
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/.env.lock`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/auth.json`

_Importance: 4 · Confidence: 1_
