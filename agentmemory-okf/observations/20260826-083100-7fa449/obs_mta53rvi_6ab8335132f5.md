---
type: discovery
title: Skill Discovery: macOS Memory Optimization
description: Technical documentation for reclaiming RAM on macOS via SSH
resource: agentmemory://observation/obs_mta53rvi_6ab8335132f5
tags: ["macOS memory management", "osascript automation", "bash arithmetic pitfalls", "launchd service management", "Hermes gateway constraints", "discovery"]
timestamp: 2026-08-26T13:38:53.786993+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 7
confidence: 1
---
# Summary

The `macos-memory-optimization` skill provides a validated methodology for freeing RAM on a remote Mac backend. It highlights a critical architectural constraint: the Hermes gateway prevents execution of any script containing `launchctl` commands, making it impossible to manage system services like Ollama directly from the interface.

## Facts
- Uses `osascript` to list and gracefully quit GUI apps via System Events.
- `vm_stat` parsing requires stripping a trailing dot from the last field to avoid bash arithmetic errors.
- `launchctl` commands (bootout/unload/load/bootstrap) are strictly blocked by the Hermes gateway's static content guard.
- Stopping Ollama via `launchctl` is impossible from the gateway; it must be done from an external shell.
- To avoid killing the gateway, always filter out launchd labels containing `hermes`.

## Concepts
- macOS memory management
- osascript automation
- bash arithmetic pitfalls
- launchd service management
- Hermes gateway constraints

## Files
- `references/launchctl-guard-and-ollama.md`
- `scripts/suspend-mini.sh`

_Importance: 7 · Confidence: 1_
