---
type: FileRead
title: Examine RPC and DB test files
description: Reading test implementations for tui_gateway and hermes_cli
resource: agentmemory://observation/obs_mwwl2zjv_825968d3ae75
tags: ["JSON-RPC", "pytest fixtures", "monkeypatching", "git discovery", "caching strategy", "fileread"]
timestamp: 2026-11-25T20:36:13.819929+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user inspected the existing test suite for the TUI gateway RPC methods and the CLI's project database interaction. This was likely done to understand how project state and repository discovery are currently tested and validated.

## Facts
- tests/tui_gateway/test_projects_rpc.py contains tests for JSON-RPC methods on the tui_gateway server.
- The test suite uses a monkeypatched `_fast_git_probe` fixture to replace real git subprocess calls with a fast directory check to prevent slow test execution.
- The `git_probe` module implements caching for repository root detection.
- Tests cover repository root caching, creating/listing projects, session info, archiving, and deleting projects.

## Concepts
- JSON-RPC
- pytest fixtures
- monkeypatching
- git discovery
- caching strategy

## Files
- `tests/tui_gateway/test_projects_rpc.py`
- `tests/hermes_cli/test_projects_db.py`

_Importance: 3 · Confidence: 1_
