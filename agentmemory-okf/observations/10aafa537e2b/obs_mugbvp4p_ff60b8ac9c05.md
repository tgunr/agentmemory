---
type: FileRead
title: Read hermes_constants.py node/path helpers
description: Lines 801-887 show Node executable resolution and path utilities
resource: agentmemory://observation/obs_mugbvp4p_ff60b8ac9c05
tags: ["Node executable resolution", "PATH management", "agent-browser validation", "legacy path migration", "fileread"]
timestamp: 2026-09-25T02:14:53.686399+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Inspected a section of hermes_constants.py containing utilities for resolving Node executables, adjusting PATH for Hermes-managed Node, validating agent-browser binaries, and checking legacy paths. These helpers support robust tool execution and migration behavior.

## Facts
- find_node_executable_on_path uses PATH, with Windows-specific .cmd/.exe candidate handling
- find_node_executable prefers a healthy managed Node install and returns None if a managed tree exists but cannot be healed
- with_hermes_node_path prepends existing Hermes-managed Node directories to PATH
- agent_browser_runnable validates an executable with a file check and version probe, while accepting npx fallback command strings
- _legacy_path_has_content treats non-empty files/directories as occupied and dangling symlinks as absent
- The returned content is truncated near display_he...

## Concepts
- Node executable resolution
- PATH management
- agent-browser validation
- legacy path migration

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 3 · Confidence: 1_
