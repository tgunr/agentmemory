---
type: file_edit
title: Implement long-running job wrapper for CDP evaluations
description: Updating qa_lib.py to handle asynchronous in-page tasks via polling
resource: agentmemory://observation/obs_mxopoydn_c9641fccc564
tags: ["CDP evaluation limits", "polling mechanism", "asynchronous JavaScript execution", "in-page job wrapper", "data chunking", "file_edit"]
timestamp: 2026-12-15T13:02:50.123845+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 7
confidence: 1
---
# Summary

The user updated the QA library to support long-running JavaScript tasks in the browser. By wrapping jobs in a global object and polling for status, the system avoids CDP timeout constraints when executing heavy tasks like full-page scrolling.

## Facts
- Introduced JOB_WRAPPER to attach asynchronous results to window.__qaJob in the browser context.
- Implemented start_job() to execute long-running JS without exceeding CDP 5s evaluation limits.
- Implemented poll_job() to monitor job completion and fetch large datasets in chunks using window.__qaJob.data.slice.
- Refactored scroll_all() to use the new polling mechanism instead of a single direct ev() call.

## Concepts
- CDP evaluation limits
- polling mechanism
- asynchronous JavaScript execution
- in-page job wrapper
- data chunking

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/qa_lib.py`

_Importance: 7 · Confidence: 1_
