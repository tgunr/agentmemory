---
type: CommandRun
title: Check Hermes CLI and server paths on pro.local
description: SSH probe of pro.local for Hermes installation and gateway files
resource: agentmemory://observation/obs_mu9oa880_988be4d1bb27
tags: ["SSH", "Hermes agent", "ACP adapter", "TUI gateway", "Python server entry point", "commandrun"]
timestamp: 2026-09-20T10:27:43.772617+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 3
confidence: 1
---
# Summary

A remote SSH probe to pro.local checked for a Hermes CLI and its Python server files. The CLI is missing, but the agent source tree contains both an ACP adapter server and a TUI gateway server under ~/.hermes/hermes-agent. This suggests the gateway may need to be launched directly from source rather than through a hermes executable.

## Facts
- SSH connection to pro.local completed with exit code 0.
- The hermes CLI is not available on pro.local; output reported "hermes not found".
- The Hermes agent source tree exists at /Users/davec/.hermes/hermes-agent.
- Server entry points were found at /Users/davec/.hermes/hermes-agent/acp_adapter/server.py and /Users/davec/.hermes/hermes-agent/tui_gateway/server.py.
- The ~/.hermes/desktop-plugins listing produced no entries on pro.local.

## Concepts
- SSH
- Hermes agent
- ACP adapter
- TUI gateway
- Python server entry point

## Files
- `/Users/davec/.hermes/hermes-agent/acp_adapter/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 3 · Confidence: 1_
