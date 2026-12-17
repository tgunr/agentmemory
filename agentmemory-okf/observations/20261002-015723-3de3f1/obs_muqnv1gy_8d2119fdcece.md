---
type: CommandRun
title: Environment Integrity and Service Health Audit
description: Comprehensive check of Python environments, venvs, and running services
resource: agentmemory://observation/obs_muqnv1gy_8d2119fdcece
tags: ["python environment isolation", "venv leakage", "pyenv", "launchd services", "site-packages leakage", "commandrun"]
timestamp: 2026-10-02T07:48:00.174601+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

The agent performed a deep diagnostic of the Python ecosystem to ensure isolation and stability. The audit confirmed that virtual environments are properly isolated from global site-packages and that all core background services are healthy and reachable.

## Facts
- pyenv 3.13.2 is clean with only pip installed (12M site-packages).
- Virtual environments (memory-server, git-auto-commit, basic-memory-backfill) show no global or user-site leakage.
- Services: gitautocommit, gateway, memory-server, and basic-memory-obsidian-backfill are all running.
- memory-server /openapi.json endpoint returns HTTP 200.
- One anaconda3 reference remains in .bash_profile, but conda hook is repaired.
- uv cache is using 22GB; backup/quarantine is 2.5GB.

## Concepts
- python environment isolation
- venv leakage
- pyenv
- launchd services
- site-packages leakage

## Files
- `~/.bash_profile`
- `~/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
