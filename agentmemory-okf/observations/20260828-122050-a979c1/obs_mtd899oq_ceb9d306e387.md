---
type: CommandRun
title: projects.py use coins updates session cwd in SQLite
description: Terminal command testing cwd-update against real session row
resource: agentmemory://observation/obs_mtd899oq_ceb9d306e387
tags: ["project session management", "cwd update", "sqlite state database", "Hermes projects script", "commandrun"]
timestamp: 2026-08-28T17:30:27.528710+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

A terminal command executed the Hermes projects.py script to switch session 0d7cdbb4088a to the 'coins' project. Before execution the session cwd was /Volumes/davec; after execution it was updated to /Volumes/projects/uv/coins, confirming the cwd-update path works against a real SQLite row. The script also linked the session to the project and noted an available AGENTS.md file.

## Facts
- Session ID 0d7cdbb4088a had cwd /Volumes/davec before script execution
- Running projects.py with 'use coins' updated session cwd to /Volumes/projects/uv/coins
- Script linked session to project 'coins' and reported AGENTS.md available at /Volumes/projects/uv/coins/AGENTS.md
- Environment variables HERMES_HOME=/tmp/projtest and HERMES_PROJECT_FILE=/tmp/projtest/projects.yaml were set
- Command exited with code 0 and no error

## Concepts
- project session management
- cwd update
- sqlite state database
- Hermes projects script

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/tmp/projtest/state.db`
- `/tmp/projtest/projects.yaml`
- `/Volumes/projects/uv/coins`

_Importance: 5 · Confidence: 1_
