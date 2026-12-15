---
type: Search
title: Search for config loading and MCP server patterns
description: Investigating where config.yaml and MCP server initialization occurs
resource: agentmemory://observation/obs_mtbetdb5_56d209dd2d52
tags: ["ContextVar", "os.environ fallback", "session management", "MCP servers", "process-global state", "search"]
timestamp: 2026-08-27T10:58:30.649782+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

The user performed a grep search to locate how configuration and MCP servers are initialized. The results show that session management in the gateway relies on a complex synchronization between ContextVars and process-global os.environ to maintain compatibility across different execution modes (CLI, cron, delegated tasks).

## Facts
- The search targeted cli, gateway, and hermes_bootstrap directories for config loading and MCP server patterns.
- gateway/session_context.py heavily uses os.environ as a fallback for ContextVar-based session state.
- gateway/shutdown_forensics.py accesses INVOCATION_ID, JOURNAL_STREAM, and HERMES_HOME via os.environ.
- The gateway uses a hybrid approach: ContextVar for concurrency-safe session management with an os.environ fallback for CLI/cron compatibility.

## Concepts
- ContextVar
- os.environ fallback
- session management
- MCP servers
- process-global state

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/shutdown_forensics.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session_context.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
