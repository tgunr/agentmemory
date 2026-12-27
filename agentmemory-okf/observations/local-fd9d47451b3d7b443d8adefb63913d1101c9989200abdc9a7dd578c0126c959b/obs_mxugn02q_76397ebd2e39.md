---
type: CommandRun
title: AgentMemory compression CLI failed due to missing sessionId or project
description: Terminal command ran node dist/cli.mjs compression --limit 3 --json
resource: agentmemory://observation/obs_mxugn02q_76397ebd2e39
tags: ["agentmemory", "CLI compression", "sessionId validation", "terminal pipeline", "commandrun"]
timestamp: 2026-12-19T13:35:59.522964+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

The agentmemory compression CLI was invoked via terminal without a sessionId or project argument, causing it to return a validation error. Because the command was piped through head and cut, the shell reported exit code 0 even though the underlying Node script failed. The operation requires an explicit session or project scope before compression can proceed.

## Facts
- Command executed from /opt/mcp/agentmemory with AGENTMEMORY_URL=http://127.0.0.1:3111
- CLI invoked: node dist/cli.mjs compression --limit 3 --json
- CLI returned success:false with error "Specify sessionId or project"
- Shell pipeline returned exit code 0 despite the CLI error
- Execution duration was 1232 ms

## Concepts
- agentmemory
- CLI compression
- sessionId validation
- terminal pipeline

## Files
- `/opt/mcp/agentmemory/dist/cli.mjs`

_Importance: 4 · Confidence: 1_
