---
type: CommandRun
title: grep for build_bundle_invocation and model-selection-routing returns no results
description: Searched Python files in /Users/davec/hermes-webui/agent
resource: agentmemory://observation/obs_mrxddn8g_ae7b92db2ab6
tags: ["grep code search", "Python codebase exploration", "commandrun"]
timestamp: 2026-07-23T10:29:48.630040+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 2
confidence: 1
---
# Summary

A recursive grep for the terms "build_bundle_invocation" and "model-selection-routing" across Python files in the agent directory returned no matches. This suggests these identifiers are either absent from the codebase, located in non-Python files, or named differently.

## Facts
- Command: grep -rn "build_bundle_invocation\|model-selection-routing" /Users/davec/hermes-webui/agent --include="*.py" 2>/dev/null | grep -v __pycache__ | head -10
- Exit code: 0
- Output: empty (no matches found)
- __pycache__ directories excluded from search

## Concepts
- grep code search
- Python codebase exploration

## Files
- `/Users/davec/hermes-webui/agent`

_Importance: 2 · Confidence: 1_
