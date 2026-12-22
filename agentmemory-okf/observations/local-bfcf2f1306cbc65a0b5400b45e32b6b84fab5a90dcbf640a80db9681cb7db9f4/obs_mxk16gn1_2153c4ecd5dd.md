---
type: conversation
title: Kilo Code integration skill view reveals no hook subsystem
description: skill_view for kilo-code-integration
resource: agentmemory://observation/obs_mxk16gn1_2153c4ecd5dd
tags: ["Kilo Code", "AgentMemory", "hook subsystem", "MCP server", "file watcher", "launchd", "kilo-code-integration", "kilo-agentmemory-integration", "conversation"]
timestamp: 2026-12-12T06:25:31.837223+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 5
confidence: 1
---
# Summary

The skill_view retrieved the kilo-code-integration skill, establishing that hook-based Kilo→AgentMemory capture is impossible on this machine because the Kilo build lacks any hook subsystem. The document instead documents four viable integration paths and the canonical consolidation/indexer workflow, and recommends adopting the user-owned kilo-agentmemory-integration skill to merge in these no-hooks findings.

## Facts
- Installed Kilo extension: kilocode.kilo-code-7.4.21-darwin-arm64 at /Users/davec/.vscode/extensions/kilocode.kilo-code-7.4.21-darwin-arm64
- Kilo globalStorage tasks dir: ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/<uuid>/
- This Kilo build has NO hook subsystem — no kilocode.hooks setting, no SessionStart/PreToolUse/PostToolUse events; hook scripts under /Volumes/AI/*-kilo-hooks/*.sh are orphaned
- Viable integration paths: MCP server via mcp_settings.json, file watcher (launchd/fswatch) on tasks JSON dir, scheduled batch indexer via cron, manual MCP side-channel
- Canonical workflow: ~/.hermes/scripts/consolidate_conversations.py → ~/data/consolidated-okf/bundle, then ~/.hermes/scripts/okf_to_agentmemory.py --bundle ~/data/consolidated-okf/bundle
- Load-bearing AM launchd plist is com.github.agentmemory.plist (net.polymicro.agentmemory.plist is missing); AM must run from /opt/homebrew/lib/node_modules/@agentmemory/agentmemory due to EPERM on /Volumes/AI/
- Related user-owned skill kilo-agentmemory-integration needs its Reorg breakage/Repair/Pitfalls sections updated with the no-hooks finding; autonomous curator cannot edit it

## Concepts
- Kilo Code
- AgentMemory
- hook subsystem
- MCP server
- file watcher
- launchd
- kilo-code-integration
- kilo-agentmemory-integration

## Files
- `/Users/davec/.vscode/extensions/kilocode.kilo-code-7.4.21-darwin-arm64`
- `~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `/opt/homebrew/lib/node_modules/@agentmemory/agentmemory`

_Importance: 5 · Confidence: 1_
