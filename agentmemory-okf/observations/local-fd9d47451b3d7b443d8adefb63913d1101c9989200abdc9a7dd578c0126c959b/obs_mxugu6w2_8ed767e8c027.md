---
type: CommandRun
title: Agentmemory compression failed for observation obs_mxubnxn8_3fd22881b163
description: post_tool_call hook output from terminal command
resource: agentmemory://observation/obs_mxugu6w2_8ed767e8c027
tags: ["agentmemory compression", "MCP server health check", "observation compression failure", "commandrun"]
timestamp: 2026-12-19T13:41:34.946666+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command performed a health check against the local agentmemory MCP server (livez 200) and then attempted to compress one session observation. The compression failed for observation obs_mxubnxn8_3fd22881b163 with status compression_failed after a single attempt, with no recovery, while the overall command completed successfully.

## Facts
- Tool: terminal, duration 47803 ms, status ok, no error
- Command slept 45s, read AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env, then checked http://127.0.0.1:3111/agentmemory/livez returning HTTP 200
- Ran node /opt/mcp/agentmemory/dist/cli.mjs compression --session local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b --retry --limit 3 --json
- Compression result: attempted 1, failed 1, recovered 0, dryRun False
- Observation obs_mxubnxn8_3fd22881b163 failed with error compression_failed after 1 attempt
- Command used python3 -c for JSON parsing and was auto-approved after being flagged for script execution

## Concepts
- agentmemory compression
- MCP server health check
- observation compression failure

## Files
- `/home/davec/.agentmemory/.env`
- `/opt/mcp/agentmemory/dist/cli.mjs`

_Importance: 5 · Confidence: 1_
