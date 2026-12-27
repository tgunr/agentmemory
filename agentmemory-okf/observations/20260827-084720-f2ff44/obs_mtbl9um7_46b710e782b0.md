---
type: Search
title: Searched run.py for platform connection and enabled patterns
description: Hermes gateway run.py search for platform config and failed platform tracking
resource: agentmemory://observation/obs_mtbl9um7_46b710e782b0
tags: ["platform connection management", "failed platform retry tracking", "gateway config plugin enabled checks", "Python async adapter connect/disconnect", "search"]
timestamp: 2026-08-27T13:59:17.308143+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

A file search was run on the Hermes gateway run.py to locate platform connection logic, config-enabled checks, and failed platform tracking. The search returned 239 matches but was truncated. Key findings include the platform config key mapping function, Teams pipeline plugin enabled check, initialization of _failed_platforms dict for retry tracking, and Teams pipeline runtime state.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/gateway/run.py with pattern matching platform append, enabled checks, connect_platform, and self._failed_platforms
- Total match count: 239; results truncated
- Found _platform_config_key() at line 3629 mapping Platform enum to config.yaml key (LOCAL→cli)
- Found _teams_pipeline_plugin_enabled() at line 3634 reading config plugins.enabled list
- Found self._failed_platforms: Dict[Platform, Dict[str, Any]] = {} at line 7093 for background reconnection tracking
- Found self._teams_pipeline_runtime = None and error tracking at lines 7087-7088

## Concepts
- platform connection management
- failed platform retry tracking
- gateway config plugin enabled checks
- Python async adapter connect/disconnect

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
