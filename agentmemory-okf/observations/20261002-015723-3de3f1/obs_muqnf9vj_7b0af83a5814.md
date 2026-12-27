---
type: CommandRun
title: Live system state inspection of Hermes services
description: Checked launchctl jobs, port 5001, memory_server deps, git-auto-commit imports, plist configs, and prune job status
resource: agentmemory://observation/obs_muqnf9vj_7b0af83a5814
tags: ["launchctl launch agents", "plist configuration", "port 5001", "PYENV_VERSION environment variable", "uv cache", "memory_server", "git-auto-commit", "commandrun"]
timestamp: 2026-10-02T07:35:44.572619+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

A shell script was executed via terminal to inspect the authoritative live state of Hermes-related services. It confirmed four launch agents are active, port 5001 is reachable, memory_server has no declared dependency files, the git-auto-commit script uses standard library imports only, the gateway plist lacks PYENV_VERSION injection, and a prune job is still running with significant uv cache usage.

## Facts
- Four launchctl jobs loaded: com.davec.hermes.gitautocommit (PID 6695), ai.hermes.gateway (PID 75660), com.mcp.memory-server (PID 6709), ai.hermes.basic-memory-obsidian-backfill (PID 6726)
- Port 5001 is OPEN on 127.0.0.1
- memory_server directory at ~/.mcp/memory_server contains __pycache__, app, database.py, models.py; no requirements.txt/pyproject.toml/setup.py found
- git-auto-commit.py imports: annotations, dataclasses, datetime, pathlib, typing, json, os, subprocess, sys, time
- basic-memory-backfill plist runs /bin/bash watch_and_clean.sh with args /Users/davec/.startup/basic-memory and /Users/davec/.basic-memory/memory.db
- gateway plist does not inject PYENV_VERSION; launchctl getenv PYENV_VERSION returns empty
- Prune job PID 90170 is STILL RUNNING; uv cache is 22G, pip cache is 148K

## Concepts
- launchctl launch agents
- plist configuration
- port 5001
- PYENV_VERSION environment variable
- uv cache
- memory_server
- git-auto-commit

## Files
- `~/.mcp/memory_server`
- `~/.hermes/scripts/git-auto-commit.py`
- `/Users/davec/Library/LaunchAgents/ai.hermes.basic-memory-obsidian-backfill.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`

_Importance: 5 · Confidence: 1_
