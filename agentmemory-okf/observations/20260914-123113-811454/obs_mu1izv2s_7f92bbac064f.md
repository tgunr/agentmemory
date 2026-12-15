---
type: CommandRun
title: Check Hermes processes on pve.local
description: SSH remote command to list running Hermes services
resource: agentmemory://observation/obs_mu1izv2s_7f92bbac064f
tags: ["process monitoring", "hermes agent", "mcp death supervisor", "remote execution", "commandrun"]
timestamp: 2026-09-14T17:37:32.685696+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

The user executed an SSH command to inspect the process list on the remote host pve.local. The output confirms that the Hermes dashboard, gateway, and isolated server instances are currently operational, along with their respective death supervisors.

## Facts
- Hermes dashboard is running on port 9119
- Hermes gateway is running via 'hermes_cli.main gateway run'
- Hermes serve is running on 127.0.0.1 with --isolated flag
- Multiple 'mcp_death_supervisor.py' instances are active to manage process lifecycles
- Processes are located in /home/davec/.hermes/hermes-agent/

## Concepts
- process monitoring
- hermes agent
- mcp death supervisor
- remote execution

## Files
- `/home/davec/.hermes/hermes-agent/venv/bin/python`
- `/home/davec/.hermes/hermes-agent/tools/mcp_death_supervisor.py`

_Importance: 3 · Confidence: 1_
