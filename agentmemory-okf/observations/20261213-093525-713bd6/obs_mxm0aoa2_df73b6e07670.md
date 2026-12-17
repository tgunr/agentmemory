---
type: CommandRun
title: Verify Hermes Agent version and running processes
description: System diagnostics via terminal
resource: agentmemory://observation/obs_mxm0aoa2_df73b6e07670
tags: ["system diagnostics", "process monitoring", "environment verification", "commandrun"]
timestamp: 2026-12-13T15:36:21.098909+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to check the Hermes Agent version and inspect running processes. This confirmed the environment setup, including Python 3.14.9 and the presence of the UI-TUI and ComfyUI MCP processes.

## Facts
- Hermes Agent version is v0.22.5+3100.g97b7187 (2026.9.24)
- Install directory: /Users/davec/.hermes/hermes-agent
- Python version: 3.14.9
- Active processes include comfyui-mcp (node), process_supervisor.sh, and ui-tui/dist/entry.js (node)

## Concepts
- system diagnostics
- process monitoring
- environment verification

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`

_Importance: 3 · Confidence: 1_
