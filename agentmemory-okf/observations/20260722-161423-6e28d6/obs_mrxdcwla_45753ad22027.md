---
type: Search
title: grep search for model-selection routing files returned no matches
description: Searched /Users/davec/hermes-webui for skill/model-selection and routing patterns
resource: agentmemory://observation/obs_mrxdcwla_45753ad22027
tags: ["grep file search", "model-selection routing", "prompt routing", "search"]
timestamp: 2026-07-23T10:29:14.105257+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 2
confidence: 1
---
# Summary

A recursive grep search was run across Python files in /Users/davec/hermes-webui looking for model-selection routing and prompt routing patterns. No files matched the search criteria, indicating these patterns or implementations do not exist in the codebase under the searched terms.

## Facts
- Command: grep -rln "skill.*model-selection\|model-selection-routing\|/route.*prompt" /Users/davec/hermes-webui --include="*.py"
- Search excluded __pycache__ and tests directories
- Output was empty (no matching files found)
- Exit code 0, no errors

## Concepts
- grep file search
- model-selection routing
- prompt routing

## Files
- `/Users/davec/hermes-webui`

_Importance: 2 · Confidence: 1_
