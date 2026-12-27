---
type: CommandRun
title: Process listing for gateway PID 47033 and MCP workers
description: Inspected running processes to find slash_worker or related workers
resource: agentmemory://observation/obs_mt33c6sr_d4f7c4f86e31
tags: ["process inspection", "MCP stdio watchdog", "hermes gateway", "commandrun"]
timestamp: 2026-08-21T15:15:03.908697+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

A ps aux grep was run to check for PID 47033, slash_worker, or "slas" processes. The gateway process (PID 47033) is running along with its MCP stdio watchdog children, but no slash_worker process exists. This confirms the gateway and its MCP subprocesses are active while no slash worker is currently running.

## Facts
- PID 47033 is running /Users/davec/.hermes/hermes-agent/.venv/bin/python -m hermes_cli.main gateway run --replace
- Multiple mcp_stdio_watchdog.py child processes (ppid 47033) supervise MCP servers
- MCP servers supervised: iMCP, mcp-server-git, brave-search, redmine-mcp-server, desktop-commander, context7-mcp, server-macos, server-puppeteer, server-sequential-thinking, browser-tools-mcp, apple-mcp, agentmemory standalone
- No process matching "slash_worker" was found in the listing

## Concepts
- process inspection
- MCP stdio watchdog
- hermes gateway

_Importance: 2 · Confidence: 1_
