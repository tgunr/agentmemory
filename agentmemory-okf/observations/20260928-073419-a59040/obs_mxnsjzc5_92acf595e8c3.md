---
type: Search
title: Search for TERMINAL_CWD pattern
description: Searching for environment variable usage in Python files
resource: agentmemory://observation/obs_mxnsjzc5_92acf595e8c3
tags: ["environment variables", "working directory", "path resolution", "TERMINAL_CWD", "search"]
timestamp: 2026-12-14T21:35:10.757499+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The search identified how the TERMINAL_CWD environment variable is handled in the codebase. Specifically, tests in test_cwd.py demonstrate that setting it to "." forces absolute path resolution, while deleting it reverts to the process's current working directory.

## Facts
- Found 36 matches for the pattern TERMINAL_CWD
- TERMINAL_CWD can be set to "." to anchor to an absolute path
- Unsetting TERMINAL_CWD causes a fallback to the absolute process cwd

## Concepts
- environment variables
- working directory
- path resolution
- TERMINAL_CWD

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tools/builtin/files/test_cwd.py`
- `/Users/davec/.hermes/hermes-agent/terminal_backends/workspace_paths.py`

_Importance: 5 · Confidence: 1_
