---
type: CommandRun
title: Cleanup agentmemory MCP processes and verify port 3111
description: Terminal command run on user device, duration 6431ms
resource: agentmemory://observation/obs_mxucassu_2512e876bbd4
tags: ["process management", "pgrep", "kill", "MCP", "port 3111", "hermes shims", "commandrun"]
timestamp: 2026-12-19T11:34:31.758254+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A shell command terminated all agentmemory-mcp/@agentmemory/mcp processes, waited, verified none remained, checked TCP port 3111 for listeners, and counted hermes standalone.mjs shims. The result shows all agentmemory-mcp processes were cleared while 4 hermes shim processes persist, and no listener was detected on port 3111.

## Facts
- Command sent SIGTERM then SIGKILL to pgrep-matched 'agentmemory-mcp|@agentmemory/mcp' processes
- 0 agentmemory-mcp processes remained after cleanup
- 4 hermes shims (MCP_Local/agentmemory/dist/standalone.mjs) still running
- lsof check on TCP port 3111 LISTEN produced no visible output
- Exit code 0, no error, command was auto-approved despite kill-process flag

## Concepts
- process management
- pgrep
- kill
- MCP
- port 3111
- hermes shims

## Files
- `MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
