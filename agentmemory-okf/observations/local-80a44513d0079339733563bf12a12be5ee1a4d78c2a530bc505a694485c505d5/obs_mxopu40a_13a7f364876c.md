---
type: file_edit
title: Patch qa_lib.py to fix scroll_all return value
description: Removing index access from poll_job return
resource: agentmemory://observation/obs_mxopu40a_13a7f364876c
tags: ["Python function patching", "Job polling", "qa library", "file_edit"]
timestamp: 2026-12-15T13:06:50.698695+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

The return value of the `scroll_all` function was incorrectly attempting to access the first element of the result from `poll_job`. The patch removes the index access to correctly return the object provided by the polling mechanism.

## Facts
- Modified function `scroll_all` in `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/qa_lib.py`
- Changed return from `poll_job(timeout=120)[0]` to `poll_job(timeout=120)`
- Linting passed successfully after the change

## Concepts
- Python function patching
- Job polling
- qa library

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/qa_lib.py`

_Importance: 5 · Confidence: 1_
