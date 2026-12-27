---
type: FileRead
title: Read Hermes config for TurboQuant and suspend-mini commands
description: Inspected lines 64-73 of the default Hermes profile configuration
resource: agentmemory://observation/obs_mt9xvr5e_5f0a58ac3e39
tags: ["Hermes configuration", "exec commands", "TurboQuant server management", "CLI lifecycle", "fileread"]
timestamp: 2026-08-26T10:16:42.286709+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

The configuration reveals helper exec commands for stopping a local TurboQuant server, resetting a Hermes session, and suspending a mini model. These commands are relevant for understanding local tool lifecycle and operation.

## Facts
- Read_file used path /Users/davec/.hermes/profiles/default/config.yaml with offset 64 and limit 10.
- The file has 133 total lines and is 4185 bytes; the read was truncated and showed lines 64-73.
- The config defines a stop command: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop, described as stopping the live TurboQuant serve.
- A reset entry uses the command hermes session reset with type exec.
- A suspend-mini entry uses bash ~/.hermes/scripts/suspend-mini.sh and has args_hint '[--dry-run]'.

## Concepts
- Hermes configuration
- exec commands
- TurboQuant server management
- CLI lifecycle

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 2 · Confidence: 1_
