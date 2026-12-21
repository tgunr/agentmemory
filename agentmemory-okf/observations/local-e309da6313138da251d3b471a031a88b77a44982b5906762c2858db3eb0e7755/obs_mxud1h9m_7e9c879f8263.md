---
type: CommandRun
title: Hermes logs show kanban dispatcher stuck repeatedly
description: Terminal command listing ~/.hermes/logs/ and grepping gateway logs for dispatch/kanban entries
resource: agentmemory://observation/obs_mxud1h9m_7e9c879f8263
tags: ["kanban dispatcher stuck", "Hermes logs", "TELEGRAM_BOT_TOKEN", "worker spawning", "gateway run", "commandrun"]
timestamp: 2026-12-19T11:55:16.522932+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal command inspected Hermes log files under ~/.hermes/logs/ and searched gateway logs for dispatch/kanban activity. The output reveals a recurring issue where the kanban dispatcher is stuck with non-empty ready queues but zero workers spawning across multiple consecutive ticks, and the coordinator profile lacks a TELEGRAM_BOT_TOKEN, disabling Telegram notifications. This indicates potential worker spawning, profile health, or credential configuration problems in the Hermes kanban system.

## Facts
- Command: ls -lat ~/.hermes/logs/ 2>/dev/null | head -20; echo ---; grep -h -i -E 'dispatch|kanban' ~/.hermes/logs/gateway*.log 2>/dev/null | tail -40
- Log files include agent.log, errors.log, gateway.log, dashboard-auth.log, mcp-stderr.log, managed-worker.log, tui_gateway_crash.log
- Repeated WARNING: kanban dispatcher stuck: ready queue non-empty for N consecutive ticks but 0 workers spawned, with N increasing from 6 to 26
- Repeated WARNING: kanban-empowered: Hermes resolved no TELEGRAM_BOT_TOKEN for the coordinator profile; Telegram messages are disabled
- Push reply dispatch succeeded for desktop client with facts_state=ok
- Command completed successfully (status: ok) in 4876 ms

## Concepts
- kanban dispatcher stuck
- Hermes logs
- TELEGRAM_BOT_TOKEN
- worker spawning
- gateway run

## Files
- `~/.hermes/logs/gateway.log`
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/errors.log`

_Importance: 5 · Confidence: 1_
