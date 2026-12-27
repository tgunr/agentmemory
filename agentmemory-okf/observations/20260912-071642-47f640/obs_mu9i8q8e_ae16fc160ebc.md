---
type: Search
title: Located _get_usage references in tui_gateway/server.py
description: grep output showing definition and call sites
resource: agentmemory://observation/obs_mu9i8q8e_ae16fc160ebc
tags: ["Python function references", "agent usage tracking", "grep code search", "search"]
timestamp: 2026-09-20T07:38:36.106628+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched for "_get_usage" in the hermes-agent TUI gateway server, finding one function definition at line 1912 and three call sites at lines 2010, 3065, and 3071. This maps where agent usage data is extracted and consumed in the codebase.

## Facts
- Function _get_usage(agent) -> dict defined at line 1912
- Called at line 2010 with sess["agent"]
- Called at line 3065 assigning baseline variable
- Called at line 3071 assigning usage variable
- File path: ~/.hermes/hermes-agent/tui_gateway/server.py

## Concepts
- Python function references
- agent usage tracking
- grep code search

## Files
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 3 · Confidence: 1_
