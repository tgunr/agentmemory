---
type: CommandRun
title: Inspected 4 launchd agents for pyenv/Python 3.13.2 dependencies
description: Ran shell script via hermes_tools.terminal to grep plist files
resource: agentmemory://observation/obs_muqn8d4v_c7507fad08cf
tags: ["launchd agents", "pyenv", "Python 3.13.2", "launchd plist ProgramArguments", "commandrun"]
timestamp: 2026-10-02T07:30:22.205586+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

Examined four launchd agent plist files to determine exactly which ones depend on pyenv Python 3.13.2. One agent directly invokes the 3.13.2 python3 binary, one uses a pyenv shim for uvicorn, one sets pyenv in PATH via bash, and the gateway agent includes pyenv/bin in PATH but doesn't specifically reference 3.13.2. This information is critical for planning any Python environment or version migration.

## Facts
- com.davec.hermes.gitautocommit.plist directly references /Users/davec/.pyenv/versions/3.13.2/bin/python3
- com.mcp.memory-server.plist references /Users/davec/.pyenv/shims/uvicorn
- ai.hermes.basic-memory-obsidian-backfill.plist runs /bin/bash with PATH including ~/.pyenv/shims and ~/.pyenv/bin
- ai.hermes.gateway.plist runs osascript/hermes; PATH includes ~/.pyenv/bin but not specifically python 3.13.2
- Command completed successfully with exit_code 0, output 2361 bytes, duration 0.15s

## Concepts
- launchd agents
- pyenv
- Python 3.13.2
- launchd plist ProgramArguments

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.hermes.gitautocommit.plist`
- `/Users/davec/Library/LaunchAgents/com.mcp.memory-server.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.basic-memory-obsidian-backfill.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
