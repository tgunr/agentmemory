---
type: Observation
title: Kilo Code has no hook subsystem; use MCP or file-watcher integration
description: Skill review of kilo-code-integration documenting verified Kilo 7.4.21 behavior and AgentMemory wiring constraints.
resource: agentmemory://observation/obs_mwclwt3i_c3c490bb48d7
tags: ["Kilo Code hooks absent", "MCP server integration", "AgentMemory", "launchd daemon", "file watcher", "conversation consolidation", "knowledge bundle indexing", "EPERM external volumes", "observation"]
timestamp: 2026-11-11T21:04:01.611598+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 8
confidence: 1
---
# Summary

The skill content confirms Kilo Code 7.4.21 on this machine lacks any hook subsystem, so the original Kilo-to-AgentMemory hook-based capture design cannot work and any hook scripts are orphaned. Viable alternatives are MCP servers, a launchd/fswatch watcher over the tasks JSON directory, or a cron batch indexer, alongside specific constraints about the AgentMemory launchd plist and /Volumes/AI EPERM. This matters because building hook-based integration would silently do nothing, and a related user-owned skill contains now-invalid hook claims that need curation adoption and merging.

## Facts
- Kilo extension installed: kilocode.kilo-code-7.4.21-darwin-arm64 (7.4.20 also present) at /Users/davec/.vscode/extensions/kilocode.kilo-code-7.4.21-darwin-arm64.
- Kilo conversation store: ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/<uuid>/.
- CRITICAL: this Kilo build has NO hook subsystem — no kilocode.hooks setting, no SessionStart/PreToolUse/PostToolUse events, no hook config file; /Volumes/AI/*-kilo-hooks/*.sh scripts are orphaned and nothing invokes them. Probe with scripts/verify_kilo_hooks.sh before assuming hook-based integration.
- Viable integration paths: (1) MCP server via mcp_settings.json — agent-triggered tool calls, NOT automatic per-message capture; (2) launchd/fswatch file watcher on the tasks JSON dir, parsing new messages and pushing to external system tagged source:kilo and task:<uuid>, deduped by content hash, survives reboots; (3) cron scheduled batch indexer for periodic full capture; (4) manual MCP side-channel sync action.
- Consolidation script: ~/.hermes/scripts/consolidate_conversations.py → ~/data/consolidated-okf/bundle (NOT ~/conversations_okf, which is empty).
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py --bundle ~/data/consolidated-okf/bundle verifies a real Kilo task is searchable via source:kilo.
- Load-bearing AM launchd plist is com.github.agentmemory.plist; net.polymicro.agentmemory.plist referenced by rule docs is MISSING — trust launchctl list | grep agentmemory over docs.
- EPERM on /Volumes/AI/: launchd/stdio cannot read external volumes; AM must run from the npm install at /opt/homebrew/lib/node_modules/@agentmemory/agentmemory, never spawned via node dist/index.mjs from the volume.
- Related user-owned skill kilo-agentmemory-integration describes a hook-repair path that does NOT apply here; its Reorg breakage/Repair/Pitfalls sections need updating with the no-hooks finding. Autonomous curator cannot edit user-owned skill; recommend `hermes curator adopt kilo-agentmemory-integration`, then merge references/kilo-no-hook-subsystem.md findings and consolidate. Until then treat kilo-agentmemory-integration as canonical reference but override its hook claims with this skill.
- Support files: references/kilo-no-hook-subsystem.md (evidence of no hook subsystem) and references/macmlx-provider-timeout.md (debug MacMLX provider timeouts from Kilo Code; output was truncated).

## Concepts
- Kilo Code hooks absent
- MCP server integration
- AgentMemory
- launchd daemon
- file watcher
- conversation consolidation
- knowledge bundle indexing
- EPERM external volumes
- npm global modules

## Files
- `/Users/davec/.vscode/extensions/kilocode.kilo-code-7.4.21-darwin-arm64`
- `~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks/`
- `/Volumes/AI/*-kilo-hooks/*.sh`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/data/consolidated-okf/bundle`
- `~/conversations_okf`
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `/opt/homebrew/lib/node_modules/@agentmemory/agentmemory`
- `references/kilo-no-hook-subsystem.md`
- `references/macmlx-provider-timeout.md`

_Importance: 8 · Confidence: 1_
