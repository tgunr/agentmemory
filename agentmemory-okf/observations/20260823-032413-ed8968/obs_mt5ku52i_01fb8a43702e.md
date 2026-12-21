---
type: FileRead
title: Kilo ↔ AgentMemory Integration skill documentation
description: Read SKILL.md lines 6-45 of 109 (truncated, offset=46 to continue)
resource: agentmemory://observation/obs_mt5ku52i_01fb8a43702e
tags: ["AgentMemory", "Kilo Code", "MCP server", "hook scripts", "session tracking", "OKF→AM indexer", "fileread"]
timestamp: 2026-08-23T09:00:27.302057+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

Read the Kilo-AgentMemory integration skill documentation describing a 2026-08-11 reorganization that broke hook wiring between Kilo Code and AgentMemory. Hooks exist at the new path but Kilo's mcp_settings.json has no agentmemory entry and hook references were not preserved, so Kilo sessions no longer roll into AgentMemory. Document includes verify and repair steps for restoring the integration.

## Facts
- Hook scripts moved from `/Volumes/AI/Servers/agentmemory-kilo-hooks/` to `/Volumes/AI/agentmemory-kilo-hooks/` during 2026-08-11 reorg
- Hooks (session-start.sh, session-end.sh, agentmemory-wrapper.sh, cleanup-stale-sessions.sh) POST session/start + session/end to AM MCP at HTTP 127.0.0.1:3111
- Hook limitation: throwaway IDs (`ses_$(date)_$$`) and capture NO transcript content — envelope only, no remember/observe
- AgentMemory is SOURCE; OKF bundles are read-only mirror (AM→OKF), not reverse
- History ingestion = OKF→AM indexer: `~/.hermes/scripts/okf_to_agentmemory.py`
- Reference session: `20260718_061804_159701` (June 18 coexistence design)
- Reorg breakage: Kilo `mcp_settings.json` is `{"mcpServers": {}}` with no `agentmemory` entry; hook wiring not preserved under kilocode settings
- Result: Kilo sessions no longer roll into AgentMemory
- Verify steps: ls hook dir, cat mcp_settings.json, curl search endpoint with AGENTMEMORY_SECRET, pgrep dist/index.mjs
- Repair steps: re-point absolute references to new hook path, register agentmemory MCP server pointing at agentmemory-wrapper.sh, restart Kilo, use OKF→AM indexer for transcript capture

## Concepts
- AgentMemory
- Kilo Code
- MCP server
- hook scripts
- session tracking
- OKF→AM indexer

## Files
- `/Users/davec/.hermes/skills/integrations/kilo-agentmemory-integration/SKILL.md`

_Importance: 4 · Confidence: 1_
