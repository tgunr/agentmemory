---
type: Search
title: Search for cwd/initial_dir references in environment tools
description: Searched *.py files under /Users/davec/.hermes/hermes-agent/tools/environments for cwd/initial_dir patterns
resource: agentmemory://observation/obs_mtk2z2up_1e93bc91fc93
tags: ["cwd/initial_dir configuration", "command preparation", "environment working directory normalization", "search"]
timestamp: 2026-09-02T12:36:57.262890+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

Searched Python files in the Hermes agent environments tools directory for cwd-related configuration patterns. Found cwd handling in modal_utils.py (command preparation and normalization) and daytona.py (default working directory). Results were truncated, indicating additional matches exist beyond the first two files shown.

## Facts
- Search pattern: TERMINAL_CWD|cwd|initial_dir
- Search path: /Users/davec/.hermes/hermes-agent/tools/environments
- File glob: *.py, limit 40, output mode: content
- modal_utils.py: defines PreparedModalExec with cwd field; _prepare_modal_exec accepts cwd param defaulting to ""
- daytona.py: accepts cwd parameter defaulting to "/home/daytona"
- Results truncated; hint suggests using offset=40 or narrower pattern

## Concepts
- cwd/initial_dir configuration
- command preparation
- environment working directory normalization

## Files
- `/Users/davec/.hermes/hermes-agent/tools/environments/modal_utils.py`
- `/Users/davec/.hermes/hermes-agent/tools/environments/daytona.py`

_Importance: 5 · Confidence: 1_
