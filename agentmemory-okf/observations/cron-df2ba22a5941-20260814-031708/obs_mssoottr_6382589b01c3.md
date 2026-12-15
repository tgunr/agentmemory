---
type: discovery
title: Kilo-AgentMemory Integration State
description: Analysis of broken session synchronization and repair plan
resource: agentmemory://observation/obs_mssoottr_6382589b01c3
tags: ["MCP server registration", "batch ingestion", "session synchronization", "hook subsystem", "discovery"]
timestamp: 2026-08-14T08:27:17.605816+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260814_031708
importance: 8
confidence: 1
---
# Summary

The integration between Kilo and AgentMemory is currently broken due to a directory reorganization and missing MCP configurations. Since the current Kilo build doesn't support live hooks, the system must rely on a batch ingestion process from OKF bundles to AgentMemory.

## Facts
- Hooks were moved from /Volumes/AI/Servers/agentmemory-kilo-hooks/ to /Volumes/AI/agentmemory-kilo-hooks/ on 2026-08-11.
- Kilo sessions no longer roll into AgentMemory because mcp_settings.json is missing the agentmemory entry.
- Kilo 7.4.21 lacks a native hook subsystem, rendering existing shell scripts orphaned for live capture.
- Transcript capture must rely on the OKF→AM indexer (~24h lag) rather than live hooks.
- The /am slash command is implemented via hermes quick_commands calling ~/.hermes/scripts/am.py.

## Concepts
- MCP server registration
- batch ingestion
- session synchronization
- hook subsystem

## Files
- `SKILL.md`
- `~/.hermes/scripts/am.py`
- `~/.agentmemory/.env`
- `path/to/mcp_settings.json`

_Importance: 8 · Confidence: 1_
