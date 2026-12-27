---
type: CommandRun
title: Check running Hermes and gateway processes
description: ps aux filtered for hermes/gateway processes
resource: agentmemory://observation/obs_mt33eakm_05693897ecc4
tags: ["process inspection", "Hermes daemon", "MCP stdio watchdog", "commandrun"]
timestamp: 2026-08-21T15:16:42.114210+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A process listing was run to inspect running Hermes-related services. The main hermes serve daemon (PID 10274) is active with high CPU usage, along with the desktop renderer and numerous MCP stdio watchdog child processes. An SSH mux socket and a snap source script are also present.

## Facts
- Main Hermes serve process running as PID 10274 using 7.0% CPU from /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve
- Hermes desktop app renderer process running as PID 9405 using 2.1% CPU
- Multiple mcp_stdio_watchdog.py processes (PIDs 10330-10352) all parented to PID 10274
- SSH mux socket process active at /var/folders/.../hermes-ssh/4f65357d40288770.sock
- Bash source process running /tmp/hermes-snap-04e24a06e11b.sh

## Concepts
- process inspection
- Hermes daemon
- MCP stdio watchdog

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`

_Importance: 3 · Confidence: 1_
