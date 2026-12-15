---
type: discovery
title: Kilo-AgentMemory Integration Status
description: Analysis of broken Kilo Code session synchronization
resource: agentmemory://observation/obs_mu0yzmul_a6145012fdd8
tags: ["MCP server configuration", "session synchronization", "hook orchestration", "AgentMemory integration", "OKF indexer", "discovery"]
timestamp: 2026-09-14T08:17:29.707216+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260914_031721
importance: 8
confidence: 1
---
# Summary

The integration between Kilo Code and AgentMemory is broken following a directory reorganization. Current Kilo sessions are not being registered in AgentMemory because the MCP server is not configured in Kilo's settings and the hook scripts are orphaned.

## Facts
- Hook scripts relocated from `agentmemory-kilo-hooks/` to `/Volumes/AI/agentmemory-hooks/`.
- Kilo `mcp_settings.json` is currently empty, preventing Kilo from calling AgentMemory via MCP.
- Kilo Code sessions are no longer rolling into AgentMemory due to broken hook wiring and missing MCP configuration.
- Existing hooks use throwaway IDs and only capture session envelopes, not full transcripts.
- Transcript ingestion relies on the OKF&rarr;AM indexer: `~/.hermes/scripts/okf_to_agentmemory.py`.
- Kilo 7.4.21 lacks a native hook subsystem, leaving the `/Volumes/AI/agentmemory-hooks/` scripts orphaned.

## Concepts
- MCP server configuration
- session synchronization
- hook orchestration
- AgentMemory integration
- OKF indexer

## Files
- `/Volumes/AI/agentmemory-hooks/`
- `$HOME/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/settings/mcp_settings.json`
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.agentmemory/.env`

_Importance: 8 · Confidence: 1_
