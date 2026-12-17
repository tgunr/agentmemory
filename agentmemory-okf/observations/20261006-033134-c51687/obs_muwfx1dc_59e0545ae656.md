---
type: CommandRun
title: Inspect running Hermes processes
description: Using pgrep to identify active CLI, gateway, and desktop application processes
resource: agentmemory://observation/obs_muwfx1dc_59e0545ae656
tags: ["process monitoring", "pgrep", "macOS process management", "commandrun"]
timestamp: 2026-10-06T08:52:13.484108+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

The user executed a bash command via Python to check the status of various Hermes-related processes. This confirms that the CLI server, gateway, and the main desktop application are currently active in the environment.

## Facts
- Detected running processes for hermes_cli.main serve (PIDs: 27398, 27745, 28691)
- Detected Hermes desktop application processes running from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/
- Hermes app includes multiple helper processes: GPU, NetworkService, Renderer, and AudioService

## Concepts
- process monitoring
- pgrep
- macOS process management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 3 · Confidence: 1_
