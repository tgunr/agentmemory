---
type: FileRead
title: Read config.yaml lines 66-95: shell commands, memory, MCP servers
description: Partial read of Hermes default profile config (131 lines total, 3946 bytes)
resource: agentmemory://observation/obs_mta0pk1b_9f87056c42ee
tags: ["config.yaml", "exec custom commands", "memory configuration", "MCP server configuration", "agentmemory", "turboquant", "fileread"]
timestamp: 2026-08-26T11:35:51.978799+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 4
confidence: 1
---
# Summary

Read a slice of the Hermes default profile config.yaml to inspect custom exec commands (turboquant switch scripts, suspend-mini restart), memory settings, and the agentmemory MCP server definition. The env block for agentmemory and remaining lines past 95 were not yet read.

## Facts
- Line 66-67: an exec-type command whose description is "Relaunch GUI apps + restart Ollama that /suspend-mini stopped" (name not shown in this slice)
- Exec commands tq08, tq14, tq27, tq-stop each run `bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh` with args 8, 14, 27, and stop respectively
- external_dirs includes ~/sources/hermes-knowledge/skills
- memory block: memory_enabled true, user_profile_enabled true, write_approval false, memory_char_limit 2200, user_char_limit 1375, provider agentmemory, flush_min_turns 6, nudge_interval 10
- mcp_servers.agentmemory uses command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs, enabled true, env block starts at line 95 (not shown)
- File is 131 lines; read was truncated, continue at offset=96

## Concepts
- config.yaml
- exec custom commands
- memory configuration
- MCP server configuration
- agentmemory
- turboquant

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 4 · Confidence: 1_
