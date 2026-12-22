---
type: Search
title: Search browser session and cloud provider helpers
description: Searching /Users/davec/.hermes/hermes-agent/tools for session and cloud provider definitions
resource: agentmemory://observation/obs_mudtofml_32c33fc8d332
tags: ["browser session management", "cloud provider selection", "CDP override and local Chromium fallback", "plugin discovery", "Python file search", "search"]
timestamp: 2026-09-23T08:09:49.339444+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 2
confidence: 1
---
# Summary

A filesystem search across the Hermes agent tools looked for browser session and cloud provider helper definitions. The visible results show session creation branching between CDP, local, and cloud modes and non-fatal plugin discovery. Because results were truncated at 30 of at least 42 matches, remaining matches still need a narrowed or offset search.

## Facts
- Searched for patterns matching def _get_session_info or def _get_cloud_provider with context 10 and limit 30.
- The search reported total_count 42 but truncated results; total_count_is_lower_bound is true, and the next page starts at offset=30.
- In browser_tool_session.py lines 290-297, session creation uses CDP override or forced local mode, otherwise calls _cloud._get_cloud_provider(); a None provider creates a local session and a non-None provider creates a cloud session or fallback.
- browser_tool_session.py line 300 defines _get_session_info(task_id: Optional[str] = None) returning Dict[str, Any]; it defaults task_id to "default", starts the browser cleanup thread, updates session activity, and uses _bt._cleanup_lock.
- The _get_session_info docstring notes that a ::local key forces local Chromium even when a cloud provider is configured.
- In browser_tool_cloud.py lines 35-42, _ensure_browser_plugins_loaded imports and calls hermes_cli.plugins._ensure_plugins_discovered and catches exceptions, logging Browser plugin discovery failed (non-fatal) at debug level.

## Concepts
- browser session management
- cloud provider selection
- CDP override and local Chromium fallback
- plugin discovery
- Python file search

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_tool_session.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_tool_cloud.py`

_Importance: 2 · Confidence: 1_
