---
type: CommandRun
title: Hermes kanban worker and TCP connection inspection
description: Inspected macOS host Mini.local for Hermes kanban worker processes and live sockets
resource: agentmemory://observation/obs_mupvet4z_392a15a0909d
tags: ["Hermes agent", "kanban task", "process inspection", "lsof TCP connections", "security scan approval", "commandrun"]
timestamp: 2026-10-01T18:31:33.631660+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A diagnostic shell command inspected a macOS host for Hermes kanban workers and their live TCP connections. It found two active CLI workers tied to kanban task IDs and one MCP supervisor process. The command required security approval before execution.

## Facts
- Hostname is Mini.local.
- Two Hermes CLI worker processes are active: PID 69308 is running kanban task t_5054147f and PID 61470 is running kanban task t_9a0b8774.
- PID 69416 is mcp_death_supervisor.py with parent-pgid 69308.
- PID 61470 has an established TCP connection from 10.1.2.7:59335 to 64.239.123.193:443.
- The terminal command triggered a HIGH security scan for an unresolved nested executable body and a possible hidden destructive command, and was approved by the user.
- The command exited with code 0.

## Concepts
- Hermes agent
- kanban task
- process inspection
- lsof TCP connections
- security scan approval

_Importance: 3 · Confidence: 1_
