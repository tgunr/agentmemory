---
type: CommandRun
title: Restart agentmemory LaunchAgent and verify iii engine processes
description: Unload/load com.github.agentmemory.plist with clean run dir and stale PID files
resource: agentmemory://observation/obs_mwuov58q_33f14864b03a
tags: ["launchctl LaunchAgent restart", "macOS launchd service management", "stale PID file cleanup", "agentmemory service deployment", "commandrun"]
timestamp: 2026-11-24T12:46:34.058178+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The agentmemory LaunchAgent was restarted cleanly: unloaded, stale run directory backed up, stale PID files deleted, then reloaded. Post-restart verification confirmed both the iii engine (with iii-config.yaml) and the node dist/index.mjs service came back up under launchctl.

## Facts
- Unloaded then reloaded ~/Library/LaunchAgents/com.github.agentmemory.plist via launchctl
- Moved ~/.iii/run to ~/.iii/run.bak-<epoch> before reload to force a clean runtime directory
- Removed stale PID files: ~/.agentmemory/iii.pid, ~/.agentmemory/iii-engine.pid, ~/.agentmemory/agentmemory-service.pid
- Verified processes after 25s wait: PID 77765 /Users/davec/.local/bin/iii --config /Users/davec/MCP_Local/agentmemory/iii-config.yaml and PID 77811 node dist/index.mjs
- Command exited 0 in 27853 ms; output included "loaded"

## Concepts
- launchctl LaunchAgent restart
- macOS launchd service management
- stale PID file cleanup
- agentmemory service deployment

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/.iii/run`
- `~/.agentmemory/iii.pid`
- `~/.agentmemory/iii-engine.pid`
- `~/.agentmemory/agentmemory-service.pid`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `dist/index.mjs`

_Importance: 5 · Confidence: 1_
