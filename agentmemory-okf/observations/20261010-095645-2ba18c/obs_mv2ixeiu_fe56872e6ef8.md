---
type: Search
title: Found compaction-v2 references across codebase
description: Searched .py files for compaction/context engine/plugin patterns in hermes-agent
resource: agentmemory://observation/obs_mv2ixeiu_fe56872e6ef8
tags: ["compaction", "context engine", "plugin fallback", "search"]
timestamp: 2026-10-10T15:03:06.434073+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A file content search for compaction-related patterns returned four matches across eval scripts, agent turn context code, and CLI web router tests. The results confirm compaction-v2 is used as a context engine identifier and that compaction integrates with plugin user context and preflight compression.

## Facts
- Searched *.py files under /Users/davec/.hermes/hermes-agent for compaction-v2, compaction_v2, context_engine.*compaction-v2, compaction.*engine.*plugin, plugin.*compaction patterns
- Found 4 matches across 3 files
- evals/compaction/scripts/jev_cycles.py line 8 mentions plugin fallback and compaction in transcript end context
- agent/turn_context.py line 1192 references plugin_user_context with preflight_compressed=compaction.compressed
- tests/hermes_cli/test_web_routers_destructive_profile_scope.py lines 339 and 342 reference context_engine "compaction-v2" and context engine "compaction-v2"

## Concepts
- compaction
- context engine
- plugin fallback

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_context.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_web_routers_destructive_profile_scope.py`

_Importance: 5 · Confidence: 1_
