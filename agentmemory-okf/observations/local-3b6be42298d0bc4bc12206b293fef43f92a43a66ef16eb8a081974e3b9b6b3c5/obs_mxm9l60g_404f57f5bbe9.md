---
type: CommandRun
title: Extracted Hermes agent startup logs from ~/.hermes/logs/agent.log
description: Diagnostic log extraction for 2026-12-13 13:47:33-13:49:30, filtering noise and limiting to 80 lines
resource: agentmemory://observation/obs_mxm9l60g_404f57f5bbe9
tags: ["log analysis", "Hermes agent startup", "gateway profile conflict", "SSH security audit", "MCP tool discovery", "unknown_execution session", "commandrun"]
timestamp: 2026-12-13T19:56:27.184405+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect Hermes agent logs from a specific time window, filtering out repetitive capability_check and provider registration lines. The logs reveal several operational issues: a gateway profile ownership conflict, an SSH password authentication security warning, two sessions stuck in unknown_execution state, and a previous gateway process that exited uncleanly. MCP tool discovery for the agentmemory server succeeded with 54 tools registered.

## Facts
- Command used: awk to select timestamp range, grep -v to exclude capability_check and registered provider lines, head -80 to limit output
- Log source: ~/.hermes/logs/agent.log
- Plugin discovery complete: 65 plugins found, 46 enabled
- Gateway error: Cannot reserve gateway profiles — Gateway runtime already owns profile /Users/davec/.hermes
- Security audit warning: SSH password authentication is ENABLED (default), flagged as brute-forceable and dangerous on internet-facing box
- Two sessions (local-638319a7... and local-af2d60a8...) remain in unknown_execution state with queued input blocked
- Gateway control socket listening at /Users/davec/.hermes/gateway.sock
- Previous gateway life (pid=10624) exited UNCLEANLY at 2026-12-13T19:40:35.232478+00:00, last heartbeat 19:47:14
- MCP server 'agentmemory' registered 54 tools including memory_recall, memory_save, memory_compress_file, memory_smart_search, etc.
- Task ID: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5

## Concepts
- log analysis
- Hermes agent startup
- gateway profile conflict
- SSH security audit
- MCP tool discovery
- unknown_execution session

## Files
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
