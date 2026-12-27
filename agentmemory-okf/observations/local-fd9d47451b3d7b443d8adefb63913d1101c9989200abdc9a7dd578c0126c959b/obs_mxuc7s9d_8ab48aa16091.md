---
type: CommandRun
title: Cleanup stale agentmemory MCP shims and verify hermes shims
description: Terminal command on user device
resource: agentmemory://observation/obs_mxuc7s9d_8ab48aa16091
tags: ["process management", "MCP shim cleanup", "agentmemory-mcp", "hermes shims", "commandrun"]
timestamp: 2026-12-19T11:32:11.089565+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to terminate stale agentmemory MCP shim processes and verify the health of hermes shims. The cleanup targeted 17 PIDs across two kill waves, then confirmed 2 leftover agentmemory-mcp processes and exactly 4 expected hermes standalone.mjs shims. This matters for maintaining clean MCP process state and preventing duplicate proxy instances.

## Facts
- Command killed two batches of PIDs (5061, 15579, 20002, 50098, 65667, 69926, 73089, 94758 and 6112, 16767, 20592, 50963, 67349, 70910, 74341, 95651, 99448) with 2-second sleeps between
- pgrep found 2 remaining stale agentmemory MCP shims: PID 56225 (npm exec @agentmemory/mcp) and PID 56340 (npx -y @agentmemory/mcp)
- 4 hermes shims matching 'MCP_Local/agentmemory/dist/standalone.mjs' are still alive, matching the expected count
- Command duration was 4276ms, exit code 0, no error

## Concepts
- process management
- MCP shim cleanup
- agentmemory-mcp
- hermes shims

## Files
- `MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
