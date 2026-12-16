---
type: file_edit
title: Refactor collect function for chunked processing
description: qa_lib.py optimization for memory and CDP stability
resource: agentmemory://observation/obs_mxopuq58_e71d1b9cdcbf
tags: ["chunked processing", "CDP call optimization", "memory management", "batch processing", "file_edit"]
timestamp: 2026-12-15T13:07:19.388714+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 6
confidence: 1
---
# Summary

The collect function was refactored to process cards in smaller batches. This change prevents long CDP (Chrome DevTools Protocol) calls and reduces memory pressure by splitting the analysis into multiple smaller in-page jobs.

## Facts
- Replaced single large card collection with a chunked approach using window.__qaRange.
- Added chunk_cards parameter with a default value of 20.
- Reduced job timeout from 300s to 180s per chunk.
- Uses document.querySelectorAll to determine the total count before iterating.

## Concepts
- chunked processing
- CDP call optimization
- memory management
- batch processing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/qa_lib.py`

_Importance: 6 · Confidence: 1_
