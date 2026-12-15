---
type: CommandRun
title: Environment Integrity and Python Version Verification
description: Checking venv isolation and project Python pins
resource: agentmemory://observation/obs_muqnj134_6243c92bf50b
tags: ["python venv isolation", "pyenv", "python version pinning", "service health check", "commandrun"]
timestamp: 2026-10-02T07:38:39.805307+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

The agent performed a safety check to ensure virtual environments are not leaking global site-packages into their runtime paths. It also verified Python version pins across different projects and confirmed that core hermes services are currently healthy and listening on expected ports.

## Facts
- The memory-server venv is successfully isolated from the pyenv global site-packages.
- Camera Grid project is pinned to Python 3.13.
- System-wide .python-version is set to 3.13.2.
- hermes-agent is pinned to Python 3.14.
- Services (gitautocommit, gateway, memory-server, basic-memory) are running and port 5001 is open.

## Concepts
- python venv isolation
- pyenv
- python version pinning
- service health check

## Files
- `~/.python-version`
- `~/Camera Grid/.python-version`
- `~/.hermes/hermes-agent/.python-version`

_Importance: 5 · Confidence: 1_
