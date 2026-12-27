---
type: CommandRun
title: Inspected Hermes gateway processes and MCP watchdogs
description: Ran ps/grep/launchctl diagnostic via mcp__desktop_commander__start_process (PID 94178)
resource: agentmemory://observation/obs_mt7h82nr_ee58e2fc5a4c
tags: ["Hermes gateway", "MCP server watchdog", "プロセス監視 / process inspection", "launchd", "commandrun"]
timestamp: 2026-08-24T16:54:51.252626+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

The agent executed a diagnostic command to list running Hermes/gateway processes, check package install times, and query launchd for hermes entries. The output shows a central hermes serve process (PID 67285) acting as parent to multiple mcp_stdio_watchdog instances that supervise individual MCP servers, alongside separate hermes_cli serve processes and the Hermes desktop renderer. This reveals the Hermes agent architecture where one gateway process manages per-MCP-server watchdogs.

## Facts
- Shell command started with PID 94178 (/bin/zsh, 30s timeout)
- hermes serve process (PID 67285) running since 7:19AM on Python 3.13.2 with --isolated flag and SSH session token
- hermes_cli.main serve processes (PID 53282, PID 64216) running from venv python on 127.0.0.1:0
- Multiple mcp_stdio_watchdog.py processes (PIDs ~68683-69725) spawned with ppid 67285, managing MCP servers: docmost-mcp, server-puppeteer, redmine-mcp-server, server-sequential-thinking, server-macos, imcp-server
- Hermes Helper renderer process (PID 10580) running from Hermes.app mac-arm64 bundle

## Concepts
- Hermes gateway
- MCP server watchdog
- プロセス監視 / process inspection
- launchd

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 5 · Confidence: 1_
