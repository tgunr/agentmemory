---
type: CommandRun
title: Grep search for context_percent and avg_tps in hermes-agent codebase
description: Searched tui_gateway/ and hermes_cli/ Python files
resource: agentmemory://observation/obs_mu9i8ci4_b685d74a328c
tags: ["grep code search", "TUI gateway", "context_percent metric", "avg_tps metric", "commandrun"]
timestamp: 2026-09-20T07:38:18.313223+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched for references to "context_percent" and "avg_tps" across Python files in the hermes-agent TUI gateway and CLI directories. Five files under tui_gateway/ were identified as containing these patterns, indicating these metrics are tracked in server logic, session contracts, common types, and slash/session method handlers.

## Facts
- Command ran in ~/.hermes/hermes-agent directory
- Patterns searched: "context_percent" and "avg_tps"
- Five matching files found in tui_gateway/
- Matching files: tui_gateway/server.py, tui_gateway/contracts/sessions.py, tui_gateway/contracts/common.py, tui_gateway/methods_slash.py, tui_gateway/methods_session.py
- Exit code 0, no error

## Concepts
- grep code search
- TUI gateway
- context_percent metric
- avg_tps metric

## Files
- `tui_gateway/server.py`
- `tui_gateway/contracts/sessions.py`
- `tui_gateway/contracts/common.py`
- `tui_gateway/methods_slash.py`
- `tui_gateway/methods_session.py`

_Importance: 3 · Confidence: 1_
