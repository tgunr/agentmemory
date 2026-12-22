---
type: CommandRun
title: Live launchd and system state diagnostic check
description: Verified gateway loaded, memory-server port open, and prune job finished
resource: agentmemory://observation/obs_muqng7y2_584aa1c223de
tags: ["launchd service management", "memory-server port 5001", "FastAPI dependencies", "watch_and_clean.sh", "commandrun"]
timestamp: 2026-10-02T07:36:28.726360+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

Executed a terminal diagnostic script via hermes_tools to inspect live system state. Confirmed the Hermes gateway (ai.hermes.gateway) and memory-server (com.mcp.memory-server) are loaded under launchd, port 5001 is open for memory-server, the prune job finished, and identified key dependencies and running processes. The observation is routine system health verification.

## Facts
- ai.hermes.gateway is loaded under launchd with PID 75660
- com.mcp.memory-server is loaded under launchd with PID 6709
- Port 5001 is OPEN on 127.0.0.1
- memory_server third-party imports include: database, datetime, dotenv, fastapi, json, logging, models, os, pydantic, sqlalchemy, typing, uuid
- watch_and_clean.sh invokes python3 at line 45 to run a cleaner script on the database
- Prune job (PID 90170) has FINISHED
- uv cache is 22G, pip cache is 148K
- fswatch is monitoring /Users/davec/.hermes with extensive exclusions

## Concepts
- launchd service management
- memory-server port 5001
- FastAPI dependencies
- watch_and_clean.sh

## Files
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`
- `/Users/davec/.cache/uv`
- `/Users/davec/Library/Caches/pip`

_Importance: 5 · Confidence: 1_
