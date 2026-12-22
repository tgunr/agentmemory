---
type: CommandRun
title: Verified memory-server, venv, launchctl services, and backfill agent state
description: Diagnostic shell command via execute_code hook
resource: agentmemory://observation/obs_muqni7k6_664d31c6eb40
tags: ["process and virtual environment verification", "launchctl service status", "memory server HTTP health check", "pyenv venv base prefix", "basic-memory-obsidian-backfill", "commandrun"]
timestamp: 2026-10-02T07:38:01.539309+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic shell script confirming that the memory-server and related agents are running under their respective virtual environments, the memory server responds over real HTTP with a valid OpenAPI spec, and launchctl services are active (gateway shows non-zero exit 75). The venv self-sufficiency check revealed pyenv is still referenced in pyvenv.cfg and the base prefix points to a pyenv Python installation, contradicting the assumption of full independence. No backfill agent logs were present.

## Facts
- PID 98249 runs memory-server uvicorn from /Users/davec/.venvs/memory-server/bin/python3 on 127.0.0.1:5001
- PID 98251 runs git-auto-commit daemon from its own venv python3
- PID 98253 runs backfill watch_and_clean.sh from /Users/davec/.hermes/skills/basic-memory-obsidian-backfill
- Memory server HTTP GET / returns HTTP 404; /openapi.json returns valid OpenAPI 3.1.0 document
- launchctl shows com.mcp.memory-server (exit 0), com.davec.hermes.gitautocommit (exit 0), ai.hermes.basic-memory-obsidian-backfill (exit 0), ai.hermes.gateway (exit 75)
- ~/.venvs/memory-server/pyvenv.cfg contains 'pyenv'; venv python base prefix is /Users/davec/.pyenv/versions/3.13.2, so venv is not fully pyenv-independent
- No backfill logs found under ~/.startup/basic-memory/*.log

## Concepts
- process and virtual environment verification
- launchctl service status
- memory server HTTP health check
- pyenv venv base prefix
- basic-memory-obsidian-backfill

## Files
- `/Users/davec/.venvs/memory-server/pyvenv.cfg`
- `/Users/davec/.venvs/memory-server/bin/python`
- `~/.startup/basic-memory/*.log`

_Importance: 5 · Confidence: 1_
