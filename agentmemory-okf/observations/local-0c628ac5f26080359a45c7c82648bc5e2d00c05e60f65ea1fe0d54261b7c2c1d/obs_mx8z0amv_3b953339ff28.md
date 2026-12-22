---
type: CommandRun
title: Inspected Hermes worker profile directory and config
description: Terminal command listing ~/.hermes/profiles/worker/ and grepping for telegram/token in config files
resource: agentmemory://observation/obs_mx8z0amv_3b953339ff28
tags: ["Hermes worker profile", "configuration inspection", "environment variable lookup", "commandrun"]
timestamp: 2026-12-04T12:39:16.951766+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect the Hermes worker profile directory at ~/.hermes/profiles/worker/. The command listed all files and directories in that location and searched for telegram or token references in config.yaml and .env. The output shows a rich directory structure with config files, state databases, auth files, and various subdirectories, but was truncated before showing full grep results.

## Facts
- Tool: terminal, duration: 104ms, status: ok, no error
- Command listed contents of ~/.hermes/profiles/worker/ directory
- Directory contains config.yaml, .env symlink to /Users/davec/.hermes/.env, auth.json, bot_relay/, cron/, sessions/, state.db, projects.db, and many other files/dirs
- Command also grepped config.yaml and .env for telegram|token patterns (output truncated)
- Task ID: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d

## Concepts
- Hermes worker profile
- configuration inspection
- environment variable lookup

## Files
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/profiles/worker/.env`
- `~/.hermes/profiles/worker/auth.json`

_Importance: 4 · Confidence: 1_
