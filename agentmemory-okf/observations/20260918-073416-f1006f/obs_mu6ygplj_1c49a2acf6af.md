---
type: discovery
title: Skill Discovery: agentmemory-reorg-recovery
description: Troubleshooting guide for AgentMemory 404 errors
resource: agentmemory://observation/obs_mu6ygplj_1c49a2acf6af
tags: ["AgentMemory", "iii engine", "better-sqlite3 ABI mismatch", "function-registry corruption", "launchctl lifecycle management", "discovery"]
timestamp: 2026-09-18T12:49:23.860999+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

The user retrieved a specialized troubleshooting skill designed to recover AgentMemory from 404 errors. The skill provides two distinct recovery paths: resolving Node-related native module ABI mismatches and fixing engine registry corruption caused by stale worker processes.

## Facts
- AgentMemory 404 errors occur after reorgs, upgrades, or restarts even if the viewer (:3113) is active.
- Topology: LaunchAgent -> launchd-wrapper.sh -> iii engine (:3111, :3112, :49134) -> iii-exec (node dist/index.mjs).
- Data is stored in /Users/davec/data/agentmemory/data/state_store.db.
- Mode A (Native Module Wipe): Fixes better-sqlite3 ABI mismatches caused by Node version bumps.
- Mode B (Registry Corruption): Fixes 404s caused by overlapping worker namespaces during race conditions during launchctl reload; requires clearing ~/.iii/workers.

## Concepts
- AgentMemory
- iii engine
- better-sqlite3 ABI mismatch
- function-registry corruption
- launchctl lifecycle management

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/.agentmemory/launchd-wrapper.sh`
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `/Users/davec/data/agentmemory/data/state_store.db`
- `~/.iii/workers`

_Importance: 6 · Confidence: 1_
