---
type: FileRead
title: Read methods_config.py JSON-RPC handler definitions
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_config.py
resource: agentmemory://observation/obs_msacdpuf_3647cf370fda
tags: ["JSON-RPC handlers", "HandlerRegistry", "method decorator", "byte-identical code split", "fileread"]
timestamp: 2026-08-01T12:22:52.691834+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

Read the beginning of methods_config.py, which defines JSON-RPC handler methods moved verbatim from server.py. The file uses a HandlerRegistry to bind handlers like projects.discover_repos for the desktop overview. Output was truncated at line 30 of 422 total lines.

## Facts
- File read from requested lines 250-280 but output returned lines 1-30 (total 422 lines, 16565 bytes)
- Docstring states handlers are config/projects/setup JSON-RPC handlers moved verbatim from server.py
- config.set remains in server.py pending an in-flight opt/model-resolution-core PR
- Handler bodies are byte-identical to pre-split server.py form, rebound onto server.py globals via method_ctx.py at install time
- Imports HandlerRegistry from .method_ctx; creates _registry, method, and _profile_scoped bindings
- Imports DEFAULT_INDICATOR_STYLE and INDICATOR_STYLES from hermes_constants
- @method("projects.discover_repos") handler returns repos for desktop overview: scanned-from-disk (cached) union session-derived
- projects.discover_repos uses _get_db(), hermes_cli.projects_db, _repo_discovery_policy(), and _repo_discovery_policy_key()
- Output truncated; hint suggests continuing at offset=31

## Concepts
- JSON-RPC handlers
- HandlerRegistry
- method decorator
- byte-identical code split

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_config.py`

_Importance: 4 · Confidence: 1_
