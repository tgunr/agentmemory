---
type: FileRead
title: AgentMemory upgrade procedure (7 steps)
description: Reference doc for upgrading the agentmemory service via launchd
resource: agentmemory://observation/obs_mwuscx1a_02d72cfa385c
tags: ["launchd service management", "AgentMemory upgrade procedure", "iii registry cache", "fileread"]
timestamp: 2026-11-24T14:24:22.078806+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

Read the upgrade-procedure reference for the agent-memory-infrastructure skill. It documents the full 7-step process for stopping, upgrading, rebuilding, and restarting the agentmemory service, including Node PATH fixes and iii cache cleanup.

## Facts
- Service managed by launchd plist at ~/Library/LaunchAgents/com.github.agentmemory.plist
- Upgrade requires stopping service, checking out v0.9.xx, rebuilding, cleaning iii registry cache, and restarting
- iii-config.yaml is untracked and may be removed by git checkout; restore from references/iii-config-template.md
- Node PATH must prefer .hermes/node/bin (Node 22) over /opt/homebrew/bin (Node 26) in plist and launchd-wrapper.sh using absolute paths
- Health check endpoint is http://127.0.0.1:3111/agentmemory/health expecting health:200
- 404 indicates worker not booted; inspect /tmp/agentmemory.stderr.log for state::list_keys or @iii-dev/helpers errors

## Concepts
- launchd service management
- AgentMemory upgrade procedure
- iii registry cache

## Files
- `references/upgrade-procedure.md`

_Importance: 4 · Confidence: 1_
