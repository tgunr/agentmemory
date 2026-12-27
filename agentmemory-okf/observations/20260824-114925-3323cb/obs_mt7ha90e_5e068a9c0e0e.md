---
type: CommandRun
title: Diagnosed desktop-commander MCP restart loop and Python env
description: post_tool_call hook via mcp__desktop_commander__start_process, PID 94817
resource: agentmemory://observation/obs_mt7ha90e_5e068a9c0e0e
tags: ["MCP server", "desktop-commander", "Python package import", "process monitoring", "commandrun"]
timestamp: 2026-08-24T16:56:32.794407+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

A diagnostic shell command was launched to check the Python 3.13.2 environment (mcp, httpx2, starlette versions), surface desktop-commander errors from Hermes logs, and query the npx package version. The logs reveal a desktop-commander MCP server restart loop with many start events on 2026-08-24. The process is still running and its full output has not yet been retrieved.

## Facts
- Process started with PID 94817 using shell /bin/zsh, timeout 40000ms
- Python 3.13.2 at /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 imports: mcp version '?', httpx2 2.7.0, starlette 1.3.1
- /Users/davec/.hermes/logs/mcp-stderr.log shows 15 'starting MCP server desktop-commander' entries between 10:19 and 11:54 on 2026-08-24, indicating repeated server restarts
- npx @wonderwhy-er/desktop-commander --version output pending; process still running, requires read_process_output

## Concepts
- MCP server
- desktop-commander
- Python package import
- process monitoring

## Files
- `/Users/davec/.hermes/logs/mcp-stderr.log`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`

_Importance: 5 · Confidence: 1_
