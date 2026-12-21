---
type: CommandRun
title: Hermes gateway startup log analysis via terminal grep/awk
description: Filtered agent.log for 2026-12-13 13:47:39 to 13:49:30 startup events
resource: agentmemory://observation/obs_mxm9l9en_821aaaa27173
tags: ["log analysis", "MCP tool discovery", "Hermes Gateway startup", "profile performance", "commandrun"]
timestamp: 2026-12-13T19:56:31.583934+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command was run to extract and filter Hermes agent startup logs between 13:47:39 and 13:49:30 on 2026-12-13. The output reveals MCP tool discovery across seven profiles with slowest being worker (23.93s) and cc (21.72s), plus an unclean previous gateway shutdown and multiple platform adapter warnings. Skill command collisions for kanban and plan were also detected during startup.

## Facts
- Command: awk time range filter on ~/.hermes/logs/agent.log, excluding capability_check/provider/plugin noise, matching startup/error/warn keywords
- Gateway control socket listening at /Users/davec/.hermes/gateway.sock
- Previous gateway pid=10624 exited UNCLEANLY at 2026-12-13T19:40:35.232478+00:00, suspected SIGKILL/OOM/VM death
- MCP tool discovery durations: default 3.16s, ai 2.33s, cc 21.72s, designer 8.25s, ollama 12.57s, systems 11.11s, worker 23.93s
- Warnings: no discord adapter, Telegram DNS-over-HTTPS fallback, Email authserv-id not configured for davec@mac.com
- Telegram connected in polling mode; skills 'kanban' and 'plan' skipped auto-registration due to core command collisions

## Concepts
- log analysis
- MCP tool discovery
- Hermes Gateway startup
- profile performance

## Files
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
