---
type: Observation
title: Kilo Code Integration skill reviewed — no hook subsystem found
description: skill_view for kilo-code-integration
resource: agentmemory://observation/obs_mwa6xflf_d49c3b4c24dd
tags: ["Kilo Code", "AgentMemory integration", "hook subsystem", "MCP server", "file watcher launchd", "batch indexer", "observation"]
timestamp: 2026-11-10T04:29:04.174667+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

Viewed the kilo-code-integration skill documenting Kilo Code 7.4.21 integration with AgentMemory. The key finding is that this Kilo build lacks any hook subsystem, invalidating the original hook-based capture design and orphaned scripts in /Volumes/AI. The skill outlines four viable integration paths and specifies the canonical consolidation/indexer scripts, correct launchd plist, and volume permission constraints. A related user-owned skill needs updating to remove hook claims but cannot be edited by the autonomous curator.

## Facts
- Installed extension: kilocode.kilo-code-7.4.21-darwin-arm64 at /Users/davec/.vscode/extensions/kilocode.kilo-code-7.4.21-darwin-arm64 (7.4.20 also present)
- Kilo globalStorage conversation store: ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/<uuid>/
- CRITICAL: Kilo 7.4.21 build has NO hook subsystem — no kilocode.hooks setting, no SessionStart/PreToolUse/PostToolUse events, no hook config file; /Volumes/AI/*-kilo-hooks/*.sh scripts are ORPHANED
- Hook-based capture must NOT be built; it will silently do nothing on this fork
- Viable integration paths: MCP server via mcp_settings.json, file watcher (launchd/fswatch) on tasks JSON dir pushing to external system with source:kilo/task:<uuid> tags and content-hash dedup, scheduled batch indexer, manual MCP side-channel sync
- Consolidation script: ~/.hermes/scripts/consolidate_conversations.py → ~/data/consolidated-okf/bundle (NOT ~/conversations_okf which is empty)
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py --bundle ~/data/consolidated-okf/bundle — verifies Kilo task searchable via source:kilo
- Load-bearing AM launchd plist: com.github.agentmemory.plist (NOT net.polymicro.agentmemory.plist, which is MISSING); verify via launchctl list | grep agentmemory
- EPERM on /Volumes/AI/: launchd/stdio cannot read external volumes; AM must run from /opt/homebrew/lib/node_modules/@agentmemory/agentmemory, never node dist/index.mjs from the volume
- User-owned skill kilo-agentmemory-integration has outdated hook-repair path; autonomous curator cannot edit it; recommend hermes curator adopt then merge no-hooks findings
- Support file: references/kilo-no-hook-subsystem.md provides evidence of missing hook subsystem

## Concepts
- Kilo Code
- AgentMemory integration
- hook subsystem
- MCP server
- file watcher launchd
- batch indexer

## Files
- `references/kilo-no-hook-subsystem.md`
- `scripts/verify_kilo_hooks.sh`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
