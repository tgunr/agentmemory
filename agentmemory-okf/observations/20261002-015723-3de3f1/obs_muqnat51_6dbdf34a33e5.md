---
type: CommandRun
title: Inspected memory-server and gitautocommit launchd plists and dependency freeze
description: Ran terminal script to verify MCP server config, loaded state, and uv cache
resource: agentmemory://observation/obs_muqnat51_6dbdf34a33e5
tags: ["launchd plist", "pip freeze", "uv cache", "MCP memory server", "launchctl list", "commandrun"]
timestamp: 2026-10-02T07:32:16.259006+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

Executed a diagnostic terminal script to check whether memory-server dependencies appear in a pip freeze file, dumped the exact launchd plist configuration for both com.mcp.memory-server and com.davec.hermes.gitautocommit, confirmed memory-server is loaded (PID 6709), and verified a background prune process is still running with a 22G uv cache. This matters for understanding how the MCP memory server is deployed and whether dependency drift could break reinstallation.

## Facts
- Freeze file ~/python-backup-20261002/freeze-3.13-3.13.2.txt contains fastapi==0.133.1, memory-profiler==0.61.0, uvicorn==0.35.0
- memory-server plist ProgramArguments = ['/Users/davec/.pyenv/shims/uvicorn', 'app.main:app', '--host', '127.0.0.1', '--port', '5001']
- memory-server plist EnvironmentVariables = {'PYTHONPATH': '/Users/davec/.mcp/memory_server'}, WorkingDirectory = /Users/davec/.mcp/memory_server
- memory-server is loaded under launchd (PID 6709, com.mcp.memory-server)
- gitautocommit plist uses /Users/davec/.pyenv/versions/3.13.2/bin/python3 running /Users/davec/.hermes/scripts/git-auto-commit.py daemon with PYTHONUNBUFFERED=1
- Background prune PID 90170 is still running; uv cache is 22G

## Concepts
- launchd plist
- pip freeze
- uv cache
- MCP memory server
- launchctl list

## Files
- `~/python-backup-20261002/freeze-3.13-3.13.2.txt`
- `/Users/davec/Library/LaunchAgents/com.mcp.memory-server.plist`
- `/Users/davec/Library/LaunchAgents/com.davec.hermes.gitautocommit.plist`
- `/Users/davec/.mcp/memory_server`
- `/Users/davec/.hermes/scripts/git-auto-commit.py`
- `/Users/davec/.cache/uv`

_Importance: 5 · Confidence: 1_
