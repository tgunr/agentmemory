---
type: Search
title: Search .py files in ~/.hermes
description: Search of /Users/davec/.hermes returned 50 path-grouped matches; output was truncated.
resource: agentmemory://observation/obs_msagyylk_435cc9da30d0
tags: ["Python script discovery", "Hermes agent skills", "session transfer and model routing scripts", "MCP tool probing", "documentation references", "search"]
timestamp: 2026-08-01T14:31:22.172905+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 3
confidence: 1
---
# Summary

A filesystem search was run across the Hermes configuration directory to locate Python file references. The result shows many skill scripts and documentation references, but the listing was truncated, so only a subset of the 50 matches is available. This is useful for discovering existing helper scripts and their invocation paths.

## Facts
- Search path was /Users/davec/.hermes with regex pattern \.py$.
- total_count was 50 matches, but the returned output was truncated before showing all results.
- Results are path-grouped: each file path appears on its own line followed by indented line-numbered content rows.
- /Users/davec/.hermes/config.yaml lines 608-620 contain command entries invoking python3 scripts: session_move.py (twice), transfer_session.py, and router.py.
- /Users/davec/.hermes/scripts/action.py line 5 references python3 ~/.hermes/scripts/action.py.
- Skill documentation references additional Python scripts, including email_unsubscribe.py, linear_api.py, maps_client.py, probe-xcode-mcp-tools.py, probe_mcp_bridge.py, hardware_check.py, and health_check.py.
- Some matches are documentation mentions rather than direct hits, such as experiment.py, train.py, evaluate.py, main.py, and parse.py appearing in markdown guides.

## Concepts
- Python script discovery
- Hermes agent skills
- session transfer and model routing scripts
- MCP tool probing
- documentation references

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/scripts/action.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py`
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 3 · Confidence: 1_
