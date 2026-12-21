---
type: CommandRun
title: Process audit: iMCP imcp-server not under Hermes watchdog
description: Checked whether imcp-server lifecycle is tied to Hermes watchdogs
resource: agentmemory://observation/obs_mt2xudko_c6e67d944b80
tags: ["MCP server lifecycle", "mcp_stdio_watchdog", "process parent-child chain", "Hermes agent spawning", "iMCP / imcp-server", "orphan process cleanup", "commandrun"]
timestamp: 2026-08-21T12:41:14.802947+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 5
confidence: 1
---
# Summary

The audit was conducted to determine whether Hermes' watchdog cleanup would also terminate iMCP's imcp-server when Hermes exits. Evidence shows imcp-server (PID 51388) is owned by the iMCP.app bundle and is not wrapped by any mcp_stdio_watchdog.py process, so Hermes shutdown does not directly manage it. Only the 10 listed MCP servers are watchdog-supervised under parent 46478.

## Facts
- imcp-server runs as PID 51388: /Applications/iMCP.app/Contents/MacOS/imcp-server, started 7:40AM, session leader (Ss), so it is launched by the iMCP app, not by Hermes
- No mcp_stdio_watchdog entry in the ps output references imcp-server or iMCP; all watchdogs target other MCP servers
- 10 Hermes watchdogs observed, all with --ppid 46478: desktop-commander, docmost-mcp (/Users/davec/MCP_Local/docmost-mcp/build/index.js), server-puppeteer, server-sequential-thinking, @onozaty/redmine-mcp-server, @upstash/context7-mcp, server-brave-search, @mcp-get-community/server-macos, agentmemory (/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs), and a uvx --with mcp==1.2.0 entry (truncated)
- Watchdogs are invoked via /Users/davec/.hermes/hermes-agent/venv/bin/python running /Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py
- Other processes present: a bash -c Hermes snapshot wrapper (PID 26776) using /tmp/hermes-snap-212ea29601a3.sh and env vars AI_AGENT=hermes-agent, HERMES_AGENT=true; an rg --files scan of /Volumes/AI (PID 27200)
- The scripted parent-chain walk of imcp-server's ancestry was included but its output was truncated

## Concepts
- MCP server lifecycle
- mcp_stdio_watchdog
- process parent-child chain
- Hermes agent spawning
- iMCP / imcp-server
- orphan process cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Applications/iMCP.app/Contents/MacOS/imcp-server`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/MCP_Local/docmost-mcp/build/index.js`

_Importance: 5 · Confidence: 1_
