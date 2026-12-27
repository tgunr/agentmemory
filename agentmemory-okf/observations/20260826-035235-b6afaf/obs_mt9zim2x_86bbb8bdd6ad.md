---
type: CommandRun
title: Inspected hermes desktop CLI and running hermes processes
description: Ran hermes desktop --help and ps aux | grep hermes on macOS
resource: agentmemory://observation/obs_mt9zim2x_86bbb8bdd6ad
tags: ["Hermes Electron desktop app", "hermes CLI backend resolution", "MCP servers via stdio watchdog", "Electron app packaging and launch", "commandrun"]
timestamp: 2026-08-26T11:02:28.420797+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Observed the hermes desktop CLI help and enumerated active hermes-related processes, revealing a multi-component stack: a Python hermes serve backend, a Python hermes-webui, a Node-based hermes agent gateway and TUI, and several MCP servers orchestrated through stdio watchdogs. This matters for understanding how the Hermes desktop app boots and resolves its backend, and which runtime processes are currently active on the developer machine.

## Facts
- hermes desktop launches the Hermes Electron app; default flow installs workspace Node deps, builds current OS unpacked Electron app, then launches packaged artifact
- hermes desktop options: --source, --build-only, --fake-boot, --ignore-existing, --hermes-root HERMES_ROOT, --cwd CWD, --skip-build, --force-build
- Running hermes serve process: python3.13 hermes serve --isolated --host 127.0.0.1 --port 0 with SSH session token file under /Users/davec/.hermes/desktop-ssh
- Running hermes-webui server.py at /Users/davec/hermes-webui/server.py
- Running hermes agent gateway: python -m hermes_cli.main gateway run --replace --external-supervisor
- Running ui-tui entry.js via node --expose-gc from /Users/davec/.hermes/node/bin/node
- Multiple mcp_stdio_watchdog.py processes manage MCP servers (macos, desktop-commander, context7-mcp, redmine-mcp-server, brave-search) via npx
- SSH mux socket active under /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh

## Concepts
- Hermes Electron desktop app
- hermes CLI backend resolution
- MCP servers via stdio watchdog
- Electron app packaging and launch

## Files
- `/Users/davec/.pyenv/versions/3.13.2/bin/hermes`
- `/Users/davec/hermes-webui/server.py`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.hermes/desktop-ssh`

_Importance: 3 · Confidence: 1_
