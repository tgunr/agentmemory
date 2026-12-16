---
type: FileRead
title: Read local environment configuration
description: Inspecting environment variable sanitization logic in local.py
resource: agentmemory://observation/obs_mto4m6zv_14662e378b5a
tags: ["environment variable sanitization", "PYTHONPATH pollution", "virtual environment isolation", "subprocess environment management", "fileread"]
timestamp: 2026-09-05T08:34:00.041261+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

The agent is inspecting how the local environment is managed and sanitized. It has identified specific logic designed to prevent Python path pollution and interpreter conflicts when spawning subprocesses or tools.

## Facts
- The file is located at /Users/davec/.hermes/hermes-agent/tools/environments/local.py
- Logic exists to prevent polluted interpreter environments from leaking into spawned tool processes
- The code explicitly removes PYTHONPATH to prevent version mismatches (e.g., between Hermes venv and uvx/browser-use tools)
- VIRTUAL_ENV is identified as a potential marker that can cause children to resolve incorrect site-packages

## Concepts
- environment variable sanitization
- PYTHONPATH pollution
- virtual environment isolation
- subprocess environment management

## Files
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`

_Importance: 5 · Confidence: 1_
