---
type: CommandRun
title: Located /compress route handler in hermes-agent codebase
description: Searched for compress references in cli_auto_maintenance.py and agent/*.py
resource: agentmemory://observation/obs_munxh8px_42fc8ddfc606
tags: ["conversation compression", "context_compressor", "compress phase handler", "commandrun"]
timestamp: 2026-09-30T09:53:54.019337+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

The agent ran a grep search to locate where the /compress route is handled. It found the compression logic primarily in agent/conversation_compression.py, where context_compressor is invoked with phase="compress" at line 4032, and detected compress triggers at line 156. Additional orphaned compression session finalization logic exists in cli_auto_maintenance.py.

## Facts
- cli_auto_maintenance.py line 33-35 references orphaned_compression_finalize_v1 and session_db.finalize_orphaned_compression_sessions
- agent/context_engine.py line 170 documents phase as host call site "preflight" / "compress"
- agent/conversation_compression.py line 156 detects compress via "compact" / "compress" / "context reduced to" keywords
- agent/conversation_compression.py line 4032 calls agent.context_compressor with phase="compress"
- Search executed via hermes_tools.terminal with exit_code 0, 991 bytes output

## Concepts
- conversation compression
- context_compressor
- compress phase handler

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_auto_maintenance.py`
- `/Users/davec/.hermes/hermes-agent/agent/context_engine.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`

_Importance: 5 · Confidence: 1_
