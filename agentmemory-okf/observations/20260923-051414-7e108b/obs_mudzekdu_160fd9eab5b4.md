---
type: discovery
title: Kilo Code integration skill: no hook subsystem, alternative paths
description: skill_view for kilo-code-integration
resource: agentmemory://observation/obs_mudzekdu_160fd9eab5b4
tags: ["Kilo Code", "AgentMemory integration", "hook subsystem", "MCP server", "launchd", "file watcher", "discovery"]
timestamp: 2026-09-23T10:50:06.635885+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 7
confidence: 1
---
# Summary

Viewed the kilo-code-integration skill, which documents that Kilo Code 7.4.21 on this machine lacks any hook subsystem, making hook-based capture impossible. It outlines four viable integration paths (MCP server, file watcher, scheduled indexer, manual side-channel) and identifies the correct consolidation/indexer scripts, launchd plist, and npm install path for AgentMemory. A related user-owned skill (kilo-agentmemory-integration) still claims a hook-repair path and must be updated with this no-hooks finding.

## Facts
- Skill name: kilo-code-integration — integrates Kilo Code with AgentMemory and external systems.
- Installed Kilo extension: kilocode.kilo-code-7.4.21-darwin-arm64 at /Users/davec/.vscode/extensions/kilocode.kilo-code-7.4.21-darwin-arm64 (7.4.20 also present).
- Kilo globalStorage: ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/<uuid>/
- CRITICAL: Kilo 7.4.21 has NO hook subsystem — no kilocode.hooks setting, no SessionStart/PreToolUse/PostToolUse events; hook scripts under /Volumes/AI/*-kilo-hooks/*.sh are orphaned.
- Viable integration paths: MCP server via mcp_settings.json; file watcher (launchd/fswatch) on tasks dir; scheduled batch indexer; manual MCP side-channel.
- Consolidation: ~/.hermes/scripts/consolidate_conversations.py → ~/data/consolidated-okf/bundle; indexer: ~/.hermes/scripts/okf_to_agentmemory.py --bundle ~/data/consolidated-okf/bundle.
- Load-bearing launchd plist: com.github.agentmemory.plist (net.polymicro.agentmemory.plist is missing).
- EPERM on /Volumes/AI/ — AgentMemory must run from /opt/homebrew/lib/node_modules/@agentmemory/agentmemory, not node dist/index.mjs from external volume.
- Related user-owned skill kilo-agentmemory-integration needs no-hooks finding merged in; recommend hermes curator adopt it.

## Concepts
- Kilo Code
- AgentMemory integration
- hook subsystem
- MCP server
- launchd
- file watcher

## Files
- `references/kilo-no-hook-subsystem.md`
- `references/macmlx-provider-timeout.md`

_Importance: 7 · Confidence: 1_
