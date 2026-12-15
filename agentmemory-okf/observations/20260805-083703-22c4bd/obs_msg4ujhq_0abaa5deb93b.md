---
type: discovery
title: System Process and Port Audit
description: Investigating running Hermes processes and port 8787 status
resource: agentmemory://observation/obs_msg4ujhq_0abaa5deb93b
tags: ["process management", "port monitoring", "macOS process tree", "hermes-webui", "discovery"]
timestamp: 2026-08-05T13:38:37.703244+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 3
confidence: 1
---
# Summary

The agent performed a diagnostic check of the local environment to identify running instances of the Hermes desktop application, the web UI server, and to verify port 8787 occupancy. This helps establish the current state of the local Hermes ecosystem.

## Facts
- Hermes desktop app is running with multiple sub-processes (GPU, Network, Renderer, Audio) located in /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- A Python process for hermes-webui/server.py is running (PID 78531)
- The system is checking for listeners on port 8787
- Hermes CLI availability is being verified via PATH

## Concepts
- process management
- port monitoring
- macOS process tree
- hermes-webui

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 3 · Confidence: 1_
