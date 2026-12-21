---
type: discovery
title: Viewed kilo-agentmemory-integration skill
description: Skill details on repairing Kilo Code ↔ AgentMemory wiring
resource: agentmemory://observation/obs_mto2maje_bd5494b09a14
tags: ["AgentMemory", "Kilo Code", "MCP server", "hook subsystem", "quick_command", "discovery"]
timestamp: 2026-09-05T07:38:05.400836+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 5
confidence: 1
---
# Summary

Viewed the kilo-agentmemory-integration skill, which documents that the Kilo Code ↔ AgentMemory integration is broken after a 2026-08-11 reorg: hook scripts were relocated, Kilo's mcp_settings.json has no agentmemory MCP entry, and Kilo 7.4.21 lacks any hook subsystem so the old hook scripts are orphaned. The skill outlines repair steps: re-point references, register the agentmemory MCP server pointing at agentmemory-wrapper.sh, restart Kilo, and rely on the OKF→AM indexer for transcript capture. A /am chat-UI quick_command is also documented for searching AM.

## Facts
- Skill name: kilo-agentmemory-integration; description: Repair and wire Kilo Code sessions into AgentMemory.
- Hook scripts at /Volumes/AI/agentmemory-hooks/ (renamed from agentmemory-kilo-hooks/ on 2026-08-23); contain session-start.sh, session-end.sh, agentmemory-wrapper.sh, cleanup-stale-sessions.sh.
- Hooks POST session/start + session/end to AM MCP at HTTP 127.0.0.1:3111; use throwaway IDs (ses_$(date)_$$) and capture no transcript content — envelope only.
- AM is SOURCE; OKF bundles are read-only mirror (AM→OKF), not reverse. History ingestion = ~/.hermes/scripts/okf_to_agentmemory.py.
- Reorg breakage: hooks relocated (Servers/ prefix dropped); Kilo mcp_settings.json is {"mcpServers": {}} with no agentmemory entry; Kilo hook wiring not preserved.
- Kilo 7.4.21 has NO hook subsystem (no kilocode.hooks setting, no SessionStart/PreToolUse events, no hook config file); old hook scripts are orphaned.
- /am slash command registered as quick_command in config.yaml via hermes config set; script ~/.hermes/scripts/am.py (stdlib only) with subcommands search, grep, recall, status, remember.
- AM secret read from last AGENTMEMORY_SECRET= line in ~/.agentmemory/.env.
- Reference session: 20260718_061804_159701 (June 18 coexistence design).

## Concepts
- AgentMemory
- Kilo Code
- MCP server
- hook subsystem
- quick_command

## Files
- `/Volumes/AI/agentmemory-hooks/`
- `~/.agentmemory/.env`
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
