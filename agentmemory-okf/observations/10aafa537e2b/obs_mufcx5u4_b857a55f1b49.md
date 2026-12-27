---
type: Search
title: Grep session_platform references in tui_gateway
description: Searched ~/.hermes/hermes-agent/tui_gateway for HERMES_SESSION_PLATFORM/session_platform usage
resource: agentmemory://observation/obs_mufcx5u4_b857a55f1b49
tags: ["session platform resolution", "TUI gateway", "code search grep", "search"]
timestamp: 2026-09-24T09:56:15.431198+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

A code search was run to locate all references to session_platform / HERMES_SESSION_PLATFORM in the tui_gateway Python codebase. The search found _resolve_session_platform() defined in server.py and called across server.py, session_workdir.py, and methods_tools.py, where it drives coding selection and session toolset filtering. This maps how session platform resolution is propagated through the TUI gateway.

## Facts
- Command: grep -rn "HERMES_SESSION_PLATFORM\|session_platform" --include=*.py tui_gateway/ | head -30
- Exit code: 0
- _resolve_session_platform() defined in tui_gateway/server.py:1416
- Referenced in server.py lines 1267, 1426, 1897, 1903, 1905, 1928
- Referenced in session_workdir.py:192
- Referenced in methods_tools.py:660
- Used with coding_selection() and _with_session_toolsets()

## Concepts
- session platform resolution
- TUI gateway
- code search grep

## Files
- `~/.hermes/hermes-agent/tui_gateway/server.py`
- `~/.hermes/hermes-agent/tui_gateway/session_workdir.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
