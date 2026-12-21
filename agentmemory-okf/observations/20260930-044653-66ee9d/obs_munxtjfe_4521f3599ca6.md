---
type: discovery
title: Kilo Code Integration skill viewed - no hook subsystem
description: skill_view for kilo-code-integration
resource: agentmemory://observation/obs_munxtjfe_4521f3599ca6
tags: ["Kilo Code integration", "AgentMemory", "hook subsystem absence", "MCP server", "file watcher", "launchd", "consolidation indexer", "discovery"]
timestamp: 2026-09-30T10:03:27.767652+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 7
confidence: 1
---
# Summary

Viewed the kilo-code-integration skill which documents that Kilo Code 7.4.21 on this machine has no hook subsystem, making hook-based capture impossible. The skill outlines four alternative integration paths (MCP server, file watcher, scheduled indexer, manual side-channel) and identifies correct consolidation/indexer scripts and AgentMemory launchd configuration. A related user-owned skill needs updating but cannot be edited by the autonomous curator.

## Facts
- Skill name: kilo-code-integration; integrates Kilo Code with AgentMemory and external systems
- Installed extension: kilocode.kilo-code-7.4.21-darwin-arm64 (also 7.4.20 present) at /Users/davec/.vscode/extensions/kilocode.kilo-code-7.4.21-darwin-arm64
- Kilo globalStorage: ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/<uuid>/
- CRITICAL: Kilo 7.4.21 has NO hook subsystem — no kilocode.hooks setting, no SessionStart/PreToolUse/PostToolUse events, no hook config file
- /Volumes/AI/*-kilo-hooks/*.sh scripts are ORPHANED — nothing invokes them
- Viable integration paths: MCP server, file watcher on tasks JSON dir via launchd/fswatch, scheduled batch indexer, manual MCP side-channel
- Consolidation: ~/.hermes/scripts/consolidate_conversations.py → ~/data/consolidated-okf/bundle
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py --bundle ~/data/consolidated-okf/bundle
- AM launchd plist: com.github.agentmemory.plist (NOT net.polymicro.agentmemory.plist which is missing)
- EPERM on /Volumes/AI/ — launchd/stdio cannot read external volumes; AM must run from /opt/homebrew/lib/node_modules/@agentmemory/agentmemory
- Related user-owned skill kilo-agentmemory-integration needs updates; autonomous curator cannot edit it

## Concepts
- Kilo Code integration
- AgentMemory
- hook subsystem absence
- MCP server
- file watcher
- launchd
- consolidation indexer

## Files
- `references/kilo-no-hook-subsystem.md`
- `scripts/verify_kilo_hooks.sh`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 7 · Confidence: 1_
