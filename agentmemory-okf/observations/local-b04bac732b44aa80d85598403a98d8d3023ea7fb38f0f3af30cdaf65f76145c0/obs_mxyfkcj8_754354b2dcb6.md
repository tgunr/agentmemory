---
type: CommandRun
title: Checked Hermes gateway logs for restart and plugin status
description: Inspected ~/.hermes/logs/gateway.log and journalctl for hermes-gateway.service
resource: agentmemory://observation/obs_mxyfkcj8_754354b2dcb6
tags: ["Hermes gateway logs", "journalctl systemd service inspection", "TELEGRAM_BOT_TOKEN configuration warning", "plugin rewiring / WebSearchProvider registration", "disk housekeeping scratch prune", "graceful restart waiting for idle", "commandrun"]
timestamp: 2026-12-22T08:17:00.788924+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 3
confidence: 1
---
# Summary

A terminal log check inspected the Hermes gateway log and systemd journal after a restart was requested. Findings show the web-search-plus plugin and adapter rewiring loaded normally, a Telegram token warning disables Telegram for the kanban-empowered coordinator, and the restart is pending idle while the gateway keeps serving. This matters for diagnosing whether the restart completes and which messaging channels are functional.

## Facts
- web-search-plus registered a native WebSearchProvider (hermes_plugins.web_search_plus.native_backend) at 2026-12-22 02:00:44
- gateway.run_plugin_rewire re-wired plugin handlers on 2 adapter(s) at 02:00:44
- WARNING: kanban-empowered coordinator profile resolved no TELEGRAM_BOT_TOKEN, so Telegram messages are disabled
- Disk housekeeping started an idle scratch-prune pass for /home/davec/.hermes at 02:05:29
- Gateway restart requested at 02:16:48; it is waiting for idle while serving normally, warning after 1800s, for chat session agent:main:local:dm:local-b04bac732b44aa80d85598403a98d8d3023ea7fb

## Concepts
- Hermes gateway logs
- journalctl systemd service inspection
- TELEGRAM_BOT_TOKEN configuration warning
- plugin rewiring / WebSearchProvider registration
- disk housekeeping scratch prune
- graceful restart waiting for idle

## Files
- `~/.hermes/logs/gateway.log`

_Importance: 3 · Confidence: 1_
