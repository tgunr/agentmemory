---
type: CommandRun
title: Process check finds hermes_cli.main serving
description: ps aux filtered for hermes/gateway/slash_worker processes
resource: agentmemory://observation/obs_mt39ycaj_ab6538035e12
tags: ["process monitoring", "hermes_cli.main", "ps aux", "commandrun"]
timestamp: 2026-08-21T18:20:15.160642+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A process listing filtered for hermes_cli.main, slash_worker, and gateway returned one match: PID 46922 running the hermes agent server via a venv Python interpreter. This confirms the hermes_cli.main serve process is active on the system.

## Facts
- PID 46922 running at 9.7% CPU
- Command: /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve --host
- No slash_worker or gateway processes found
- Exit code 0

## Concepts
- process monitoring
- hermes_cli.main
- ps aux

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 3 · Confidence: 1_
