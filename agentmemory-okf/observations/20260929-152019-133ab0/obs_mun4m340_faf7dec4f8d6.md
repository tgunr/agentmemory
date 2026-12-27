---
type: Search
title: Search dispatcher spawning and CLI references
description: Search of kanban_db_dispatch.py returned 211+ matches and was truncated
resource: agentmemory://observation/obs_mun4m340_faf7dec4f8d6
tags: ["Python dispatcher", "worker spawning", "circuit breaker", "import cycle breaking", "monkeypatching compatibility", "search"]
timestamp: 2026-09-29T20:25:51.165831+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 1
confidence: 1
---
# Summary

A targeted search looked for dispatcher spawn logic and CLI/process references in the kanban dispatcher module. The result confirms the file contains worker spawning and related dispatch infrastructure, but the output is truncated and needs a narrower follow-up query.

## Facts
- Tool search_files searched /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py with pattern "def _default_spawn|PYTHON|sys\.executable.*-m|hermes_cli", context 10, limit 20, and output_mode content.
- Result reported total_count 211 with total_count_is_lower_bound true; output was truncated after the first file path and a few lines.
- The first match is the module docstring for kanban_db_dispatch.py, describing crash/stale/orphan detection, failure accounting, a respawn circuit breaker, memory-aware concurrency caps, dispatch_once, worker spawning via _default_spawn, worker-log rotation, and a long-lived run_daemon loop.
- The docstring says the module was split out of hermes_cli.kanban_db and uses late-bound helpers via _kb to break import cycles while preserving monkeypatching of kanban_db.

## Concepts
- Python dispatcher
- worker spawning
- circuit breaker
- import cycle breaking
- monkeypatching compatibility

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 1 · Confidence: 1_
