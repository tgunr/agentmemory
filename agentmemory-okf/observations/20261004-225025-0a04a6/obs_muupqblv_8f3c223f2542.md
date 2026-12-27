---
type: discovery
title: Hermes runtime environment and webui layout
description: Inspected how hermes is invoked and surrounding project structure
resource: agentmemory://observation/obs_muupqblv_8f3c223f2542
tags: ["hermes-agent", "FastAPI", "Uvicorn", "virtualenv", "project layout", "discovery"]
timestamp: 2026-10-05T03:51:23.968742+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

Explored how hermes is launched and what dependencies are available. The agent runs from a shell wrapper backed by a dedicated venv with FastAPI/Uvicorn, and a separate hermes-webui project exists with its own virtualenv and tooling. This establishes the runtime layout for subsequent debugging or development work.

## Facts
- hermes executable resolves to /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes, a shell script (#!/bin/sh)
- hermes-agent venv (python 3.11) has hermes-agent 0.21.5 (editable install from /Users/davec/.hermes/hermes-agent), fastapi 0.133.1, uvicorn 0.41.0
- hermes-webui at /Users/davec/hermes-webui has its own .venv, api/, bootstrap.py, ctl.sh, Dockerfiles, and docs
- hermes-webui last modified Aug 26 2025; project dir contains 49 entries

## Concepts
- hermes-agent
- FastAPI
- Uvicorn
- virtualenv
- project layout

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/hermes-webui/`

_Importance: 3 · Confidence: 1_
