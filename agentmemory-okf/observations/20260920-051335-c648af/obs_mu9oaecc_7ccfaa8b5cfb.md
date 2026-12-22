---
type: CommandRun
title: Remote pve.local Hermes server.py check
description: SSH diagnostic to pve.local for Hermes CLI and gateway paths
resource: agentmemory://observation/obs_mu9oaecc_7ccfaa8b5cfb
tags: ["SSH remote command execution", "BatchMode SSH", "Hermes agent", "ACP adapter", "TUI gateway", "server.py discovery", "commandrun"]
timestamp: 2026-09-20T10:27:51.704562+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 3
confidence: 1
---
# Summary

A post-tool SSH diagnostic checked pve.local for the Hermes CLI and server.py files. The hermes command was not found, but both ACP adapter and TUI gateway server files exist under /home/davec/.hermes/hermes-agent, suggesting Hermes components are present as source/code rather than a PATH-installed CLI.

## Facts
- SSH command to pve.local used ConnectTimeout=5 and BatchMode=yes and completed with exit_code 0.
- Command output included the text "hermes not found".
- Find discovered /home/davec/.hermes/hermes-agent/acp_adapter/server.py.
- Explicit check confirmed /home/davec/.hermes/hermes-agent/tui_gateway/server.py exists.

## Concepts
- SSH remote command execution
- BatchMode SSH
- Hermes agent
- ACP adapter
- TUI gateway
- server.py discovery

## Files
- `/home/davec/.hermes/hermes-agent/acp_adapter/server.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 3 · Confidence: 1_
