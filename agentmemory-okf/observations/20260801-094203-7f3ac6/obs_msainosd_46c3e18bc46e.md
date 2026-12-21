---
type: Search
title: Found terminal.cwd resolution logic in server.py
description: Search for session_cwd/terminal.cwd patterns in tui_gateway/server.py
resource: agentmemory://observation/obs_msainosd_46c3e18bc46e
tags: ["terminal.cwd resolution", "per-profile workspace configuration", "TUI gateway session cwd", "search"]
timestamp: 2026-08-01T15:18:35.535768+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 5
confidence: 1
---
# Summary

A file search on tui_gateway/server.py revealed terminal.cwd resolution functions including _configured_cwd_from_cfg, _profile_configured_cwd, and _launch_configured_cwd, along with a _CWD_PLACEHOLDERS set. These functions handle workspace directory resolution for TUI sessions, with issue #40334 referenced regarding per-profile cwd staleness. The search results were truncated and may contain additional matches.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/tui_gateway/server.py with pattern session_cwd|terminal.*cwd|reconcile.*cwd|_register_session_cwd
- Found _CWD_PLACEHOLDERS set {".", "auto", "cwd"} at line 1295
- Found _configured_cwd_from_cfg() at line 1298 resolves terminal.cwd from config mapping, returns None for placeholders/missing/nonexistent dirs
- Found _profile_configured_cwd() at line 1316 resolves per-profile terminal.cwd from that profile's config.yaml (issue #40334)
- Found _launch_configured_cwd() at line 1346 resolves launch profile terminal.cwd from config.yaml directly
- Results truncated; hint suggests using offset=50 or narrower pattern

## Concepts
- terminal.cwd resolution
- per-profile workspace configuration
- TUI gateway session cwd

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
