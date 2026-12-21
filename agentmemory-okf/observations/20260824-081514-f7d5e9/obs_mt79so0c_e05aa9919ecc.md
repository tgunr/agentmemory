---
type: CommandRun
title: Listed running Hermes agent and MCP child processes
description: ps aux filtered on hermes|turboquant, run via zsh, process PID 93150, 12s timeout
resource: agentmemory://observation/obs_mt79so0c_e05aa9919ecc
tags: ["Hermes agent CLI", "MCP stdio server watchdog", "process inspection with ps aux", "Electron desktop app", "isolated SSH session serve", "commandrun"]
timestamp: 2026-08-24T13:26:55.112309+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 2
confidence: 1
---
# Summary

An inspection of running processes showed the full Hermes stack on macOS: desktop app renderer, several CLI serve instances, a gateway, and isolated SSH-backed server, plus stdio-watchdog-launched MCP servers. This confirms the local Hermes runtime topology and which MCP integrations are active. The turboquant filter produced no visible matches in the truncated output.

## Facts
- Command run: ps aux | grep -E 'hermes|turboquant' | grep -v grep | head -40; output was truncated after ~40 matching lines.
- Hermes desktop app renderer (Hermes Helper Renderer) PID 10580, started Sun03AM, 39:19 CPU time, loading app.asar from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app.
- Main Hermes CLI server PID 53282: /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve --host 127.0.0.1 --port 0, started 2:13PM, 31:42 CPU time.
- Isolated Hermes serve PID 67285: /Users/davec/.pyenv/versions/3.13.2/bin/hermes serve --isolated --host 127.0.0.1 --port 0 with an SSH session token file under /Users/davec/.hermes/desktop-ssh/...; started 7:19AM, 2:40 CPU time.
- Gateway process PID 65374: hermes_cli.main gateway run --replace --external-supervisor, using /Users/davec/.hermes/hermes-agent/.venv/bin/python, started 2:41PM.
- Profile server PID 64216: hermes_cli.main --profile cc serve --host 127.0.0.1 --port 0, started 7:15AM.
- Six mcp_stdio_watchdog.py processes (--ppid 67285) spawn MCP servers: mcp-atlassian==0.11.12, @upstash/context7-mcp@latest, mcp-server-git (with mcp==1.2.0 and mcp-server-git==0.5.0), @mcp-get-community/server-macos, @modelcontextprotocol/server-brave-search, and a truncated @wonderwh... package.
- No turboquant-related process output appeared before truncation.

## Concepts
- Hermes agent CLI
- MCP stdio server watchdog
- process inspection with ps aux
- Electron desktop app
- isolated SSH session serve

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/Users/davec/.pyenv/versions/3.13.2/bin/hermes`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 2 · Confidence: 1_
