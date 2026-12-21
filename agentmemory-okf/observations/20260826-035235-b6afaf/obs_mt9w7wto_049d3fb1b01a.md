---
type: CommandRun
title: uplauncher binary not found or responding
description: Terminal check from /Users/davec
resource: agentmemory://observation/obs_mt9w7wto_049d3fb1b01a
tags: ["uplauncher", "command not found", "CLI tool availability", "commandrun"]
timestamp: 2026-08-26T09:30:10.280699+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

The agent probed for the uplauncher executable via PATH lookup, a local directory listing, and a bounded filesystem search, then attempted to invoke uplauncher subcommands. All attempts failed: the binary is not installed or accessible, and uplauncher is not responding, so tool registry/model listing is unavailable in this environment.

## Facts
- `which uplauncher` returned "(not on PATH)"
- No uplauncher files exist in /Users/davec/MCP_Local/
- find maxdepth 4 under /Users/davec found no uplauncher* matches
- `uplauncher list` and `uplauncher models` both failed with "(uplauncher not responding)"
- Command exit code was 0 with no error

## Concepts
- uplauncher
- command not found
- CLI tool availability

_Importance: 2 · Confidence: 1_
