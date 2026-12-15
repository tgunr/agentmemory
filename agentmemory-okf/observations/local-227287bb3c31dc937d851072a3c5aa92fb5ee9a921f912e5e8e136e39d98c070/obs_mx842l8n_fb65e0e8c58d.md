---
type: discovery
title: Kilo Code Integration Capabilities and Constraints
description: Analysis of Kilo Code extension and integration paths with AgentMemory
resource: agentmemory://observation/obs_mx842l8n_fb65e0e8c58d
tags: ["hook subsystem", "MCP server", "file watcher", "AgentMemory", "kilo-code-integration", "discovery"]
timestamp: 2026-12-03T22:13:15.911640+00:00
source: agentmemory
session_id: local-227287bb3c31dc937d851072a3c5aa92fb5ee9a921f912e5e8e136e39d98c070
importance: 9
confidence: 1
---
# Summary

Discovered that the current Kilo Code installation does not support the hook-based integration mechanism previously assumed. This renders existing hook scripts useless and necessitates alternative integration strategies like file watching or MCP servers. Documentation for the user-owned `kilo-agentmemory-integration` skill needs updating to reflect this architectural reality.

## Facts
- Installed Kilo extension: `kilocode.kilo-code-7.4.21-darwin-arm64`
- CRITICAL: This Kilo build lacks a hook subsystem (no `SessionStart`, `PreToolUse`, or `PostToolUse` events).
- Existing scripts in `/Volumes/AI/*-kilo-hooks/*.sh` are orphaned and non-functional.
- Kilo task storage location: `~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/<uuid>/`
- Viable integration paths: MCP server (stdio), File watcher on task JSON dir, Scheduled batch indexer, or Manual MCP side-channel.
- AgentMemory launchd plist is `com.github.agentmemory.plist` (not `net.polymicro.agentmemory.plist`).
- EPERM issues exist on `/Volumes/AI/` for launchd/stdio; AM must run from `/opt/homebrew/lib/node_modules/@agentmemory/agentmemory`.

## Concepts
- hook subsystem
- MCP server
- file watcher
- AgentMemory
- kilo-code-integration

## Files
- `/Users/davec/.vscode/extensions/kilocode.kilo-code-7.4.21-darwin-arm64`
- `~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 9 · Confidence: 1_
