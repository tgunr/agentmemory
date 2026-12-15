---
type: FileRead
title: Read am.py script
description: Inspecting Agent Memory CLI implementation
resource: agentmemory://observation/obs_mspejgiz_337d87169385
tags: ["CLI command implementation", "API integration", "Agent Memory", "Python urllib", "fileread"]
timestamp: 2026-08-12T01:19:52.424929+00:00
source: agentmemory
session_id: 20260811_193703_9f57d0
importance: 3
confidence: 1
---
# Summary

I read a portion of the `am.py` script to understand how the Agent Memory search command is implemented. This provides insight into how queries are structured and how results from different sources are displayed to the user.

## Facts
- The script contains a `cmd_search` function that interfaces with the `/agentmemory/search` endpoint.
- Search results are parsed to identify source type (kilo, hermes, or am) based on concepts.
- The script uses `urllib.request` for HTTP communications.
- Helper functions `_as_text` and `_snippet` handle formatting of facts and text content.

## Concepts
- CLI command implementation
- API integration
- Agent Memory
- Python urllib

## Files
- `/Users/davec/.hermes/scripts/am.py`

_Importance: 3 · Confidence: 1_
