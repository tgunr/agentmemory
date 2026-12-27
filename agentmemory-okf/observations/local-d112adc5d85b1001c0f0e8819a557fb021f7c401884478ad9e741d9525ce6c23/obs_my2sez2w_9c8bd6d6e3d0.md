---
type: discovery
title: Kilo ↔ AgentMemory Integration Skill Content
description: Skill describing repair steps and verified facts for wiring Kilo Code sessions into AgentMemory
resource: agentmemory://observation/obs_my2sez2w_9c8bd6d6e3d0
tags: ["AgentMemory integration", "Kilo Code hooks", "MCP server registration", "session lifecycle", "OKF→AM indexer", "/am slash command", "discovery"]
timestamp: 2026-12-25T09:27:49.784743+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 7
confidence: 1
---
# Summary

The skill_view call retrieved the kilo-agentmemory-integration skill content. It documents verified facts about hook script locations and limitations, the reorg breakage that disconnected Kilo sessions from AgentMemory, repair steps to re-wire the integration, and the /am slash command for chat-UI search. The content was truncated but covered all major sections.

## Facts
- Hook scripts located at /Volumes/AI/agentmemory-hooks/ (renamed from agentmemory-kilo-hooks/ in 2026-08-23 rename); Hermes-facing okf_* scripts renamed to mirror-okf.sh/okf-bridge.py
- Hook scripts contain session-start.sh, session-end.sh, agentmemory-wrapper.sh, cleanup-stale-sessions.sh; POST session/start+session/end to AM MCP at 127.0.0.1:3111
- Limitation: hooks use throwaway IDs (ses_$(date)_$$) and capture no transcript content — envelope only, no remember/observe
- AM is SOURCE; OKF bundles are read-only mirror (AM→OKF), not reverse
- History ingestion = OKF→AM indexer at ~/.hermes/scripts/okf_to_agentmemory.py
- Reference session: 20260718_061804_159701 (June 18 coexistence design)
- Reorg breakage: hooks relocated (Servers/ prefix dropped), Kilo mcp_settings.json has empty mcpServers (no agentmemory entry), Kilo hook wiring not preserved, custom_modes.yaml unrelated
- Kilo can't call AM via MCP because mcp_settings.json lacks agentmemory entry; .backup only has generic memory/basic-memory
- Repair: re-point absolute references to /Volumes/AI/agentmemory-hooks/, register agentmemory MCP server in Kilo mcp_settings.json pointing at agentmemory-wrapper.sh, verify wrapper resolves /Volumes/AI/agentmemory/dist, restart Kilo
- Transcript capture relies on OKF→AM indexer run after every consolidation
- /am slash command registered as quick_command in config.yaml; script at ~/.hermes/scripts/am.py (stdlib only)
- /am subcommands: search, grep (session-id dump), recall (alias for search), status (AM health + vector size), remember (push note into AM)

## Concepts
- AgentMemory integration
- Kilo Code hooks
- MCP server registration
- session lifecycle
- OKF→AM indexer
- /am slash command

## Files
- `/Volumes/AI/agentmemory-hooks/`
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am.py`
- `~/.agentmemory/.env`

_Importance: 7 · Confidence: 1_
