---
type: CommandRun
title: Patched LaunchAgent plists to use venv interpreters and reloaded agents
description: macOS LaunchAgents migration from pyenv shims to project venvs
resource: agentmemory://observation/obs_muqni2sr_d1e7c46f3fad
tags: ["LaunchAgent", "plist", "launchctl", "venv", "pyenv", "macOS サービス管理", "commandrun"]
timestamp: 2026-10-02T07:37:55.368009+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 7
confidence: 1
---
# Summary

Executed a Python script that migrated three macOS LaunchAgent plist files from pyenv-managed Python/uvicorn to dedicated virtual environments under /Users/davec/.venvs/. Each plist was backed up, patched (ProgramArguments or EnvironmentVariables PATH), then unloaded and reloaded via launchctl. All agents are running and port 5001 (memory-server) is open, confirming the migration succeeded.

## Facts
- Backed up three plist files to ~/python-backup-20261002/plists/
- com.mcp.memory-server.plist: ProgramArguments changed from /Users/davec/.pyenv/shims/uvicorn to /Users/davec/.venvs/memory-server/bin/uvicorn; PATH set to venv bin first
- com.davec.hermes.gitautocommit.plist: interpreter changed from /Users/davec/.pyenv/versions/3.13.2/bin/python3 to /Users/davec/.venvs/git-auto-commit/bin/python3; PATH set accordingly
- ai.hermes.basic-memory-obsidian-backfill.plist: EnvironmentVariables PATH prepended with /Users/davec/.venvs/basic-memory-backfill/bin
- All three agents unloaded via launchctl unload/bootout, then reloaded via launchctl load
- Verification shows all four services listed: com.davec.hermes.gitautocommit (98251), ai.hermes.gateway (75660), com.mcp.memory-server (98249), ai.hermes.basic-memory-obsidian-backfill (98253)
- Port 5001 verified OPEN after reload

## Concepts
- LaunchAgent
- plist
- launchctl
- venv
- pyenv
- macOS サービス管理

## Files
- `/Users/davec/Library/LaunchAgents/com.mcp.memory-server.plist`
- `/Users/davec/Library/LaunchAgents/com.davec.hermes.gitautocommit.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.basic-memory-obsidian-backfill.plist`
- `~/python-backup-20261002/plists/`

_Importance: 7 · Confidence: 1_
