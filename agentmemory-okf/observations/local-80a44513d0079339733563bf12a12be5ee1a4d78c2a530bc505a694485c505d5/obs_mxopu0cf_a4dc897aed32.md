---
type: file_edit
title: Patch poll_job in qa_lib.py
description: Fixing data retrieval logic in job polling function
resource: agentmemory://observation/obs_mxopu0cf_a4dc897aed32
tags: ["job polling", "error handling", "data slicing", "Python polling loop", "file_edit"]
timestamp: 2026-12-15T13:06:45.951697+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

The poll_job function was updated to prevent errors when the job count (st["n"]) is zero or missing. It now correctly returns the available data window directly in such cases instead of entering a loop.

## Facts
- Modified poll_job function to handle cases where st["n"] is falsy.
- Added a check: if not st["n"], return the full window.__qaJob.data immediately.
- Changed loop to use st["n"] directly instead of a local variable n.

## Concepts
- job polling
- error handling
- data slicing
- Python polling loop

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/qa_lib.py`

_Importance: 5 · Confidence: 1_
