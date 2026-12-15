---
type: discovery
title: AgentMemory Recovery Skill Details
description: Information on troubleshooting AgentMemory 404 errors and version compatibility
resource: agentmemory://observation/obs_mxolyo2d_74f5713460a7
tags: ["AgentMemory recovery", "Node version compatibility", "launchd environment variables", "iii engine topology", "state registration error", "discovery"]
timestamp: 2026-12-15T11:18:24.853112+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 7
confidence: 1
---
# Summary

The user retrieved the 'agentmemory-reorg-recovery' skill, which outlines specific troubleshooting steps for AgentMemory 404 errors. It identifies critical versioning issues with Node and iii-state engine compatibility, providing exact commands for PATH fixes.

## Facts
- AgentMemory 404 errors occur after reorgs, upgrades, or restarts despite the viewer serving.
- Node version requirement: iii worker requires Node 22 (found in ~/.hermes/node/bin/node), not Node 26.
- Path fix: Prepend ~/.hermes/node/bin to PATH in ~/Library/LaunchAgents/com.github.agentmemory.plist and ~/.agentmemory/launchd-wrapper.sh.
- Version compatibility: v0.9.27 is the last stable version; v0.9.33+ causes 404s due to missing state::list_keys registration in the iii-state worker.
- Topology: iii engine holds ports :3111 (REST), :3112 (streams), and :49134 (WS); viewer is on :3113.
- Data storage: /Users/davec/data/agentmemory/data/state_store.db.

## Concepts
- AgentMemory recovery
- Node version compatibility
- launchd environment variables
- iii engine topology
- state registration error

## Files
- `~/.agentmemory/launchd-wrapper.sh`
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `/Users/davec/data/agentmemory/data/state_store.db`

_Importance: 7 · Confidence: 1_
