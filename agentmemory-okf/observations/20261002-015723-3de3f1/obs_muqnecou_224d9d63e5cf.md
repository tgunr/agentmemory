---
type: CommandRun
title: Live state check of hermes agents, memory-server port, and pyenv deps
description: Ran shell commands via hermes_tools terminal to inspect services, port 5001, prune job, caches, and uvicorn
resource: agentmemory://observation/obs_muqnecou_224d9d63e5cf
tags: ["launchctl service monitoring", "port health check", "Python dependency verification", "commandrun"]
timestamp: 2026-10-02T07:35:01.563498+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

A shell script executed via hermes_tools terminal inspected the live state of Python-dependent agents, verified memory-server on port 5001, checked background prune job 90170, measured cache disk usage, and confirmed uvicorn dependencies in pyenv 3.13.2. All hermes services are loaded, memory-server is reachable, the prune job remains active, and uvicorn 0.35.0 is intact.

## Facts
- launchctl shows ai.hermes.webui-watchdog, ai.hermes.webui (PID 6719), com.davec.hermes.gitautocommit (PID 6695), ai.hermes.gateway (PID 75660), com.mcp.memory-server (PID 6709), ai.hermes.basic-memory-obsidian-backfill (PID 6726) loaded
- memory-server port 5001 is OPEN and reachable
- background prune job PID 90170 is STILL RUNNING
- ~/.cache/uv is 22G and ~/Library/Caches/pip is 1.8G
- uvicorn 0.35.0 is installed at ~/.pyenv/versions/3.13.2/lib/python3.13/site-packages/

## Concepts
- launchctl service monitoring
- port health check
- Python dependency verification

## Files
- `~/.cache/uv`
- `~/Library/Caches/pip`
- `~/.pyenv/versions/3.13.2/lib/python3.13/site-packages/uvicorn`

_Importance: 5 · Confidence: 1_
