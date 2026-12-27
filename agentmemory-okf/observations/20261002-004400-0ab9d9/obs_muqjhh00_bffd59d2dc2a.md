---
type: CommandRun
title: List of running Hermes-related processes
description: ps output filtered for hermes on macOS user davec
resource: agentmemory://observation/obs_muqjhh00_bffd59d2dc2a
tags: ["process monitoring", "Hermes agent", "MCP server", "fswatch", "macOS daemon", "commandrun"]
timestamp: 2026-10-02T05:45:28.651666+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 4
confidence: 1
---
# Summary

A terminal command listed all running processes matching "hermes" on the user's macOS system. The output reveals the Hermes agent ecosystem is active, including the desktop app, web UI, git auto-commit daemon, memory backfill watcher, browser harness, and multiple MCP server supervisors. Several Python processes under uv/tool and mcp_death_supervisor indicate active agent tooling and MCP server management.

## Facts
- Command: ps -Ao pid,ppid,pgid,command | grep -iE "hermes" | grep -v grep | cut -c1-200
- PID 6695 runs /Users/davec/.hermes/scripts/git-auto-commit.py daemon under Python 3.13.2
- PID 6719 runs hermes-webui/server.py from /Users/davec/.venv
- PID 6726/6755 run watch_and_clean.sh for basic-memory obsidian backfill
- PID 19489 runs fswatch recursive monitoring with multiple exclusions
- PID 81326 is the Hermes desktop app (Hermes.app mac-arm64)
- Multiple mcp_death_supervisor.py and uv tool uvx processes for mcp-server-git and mcp-atlassian are running
- Processes are organized under several process groups including 6695, 75660, 75717

## Concepts
- process monitoring
- Hermes agent
- MCP server
- fswatch
- macOS daemon

## Files
- `/Users/davec/.hermes/scripts/git-auto-commit.py`
- `/Users/davec/hermes-webui/server.py`
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_death_supervisor.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 4 · Confidence: 1_
