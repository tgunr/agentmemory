---
type: file_edit
title: Enhance JavaScript error tracking in qa_lib.py
description: Updating error listener to capture resource errors
resource: agentmemory://observation/obs_mxop8z7v_f06f846fbfe5
tags: ["JavaScript error handling", "Resource error tracking", "Event listener interception", "QA instrumentation", "file_edit"]
timestamp: 2026-12-15T12:50:24.715497+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

The error listener in the embedded JS was upgraded to distinguish between global window errors and specific element/resource errors. This allows the QA library to track resource loading failures (reserrors) separately from standard runtime errors.

## Facts
- Modified the embedded JavaScript string in qa_lib.py
- Added logic to check if error target is not the window object
- Implemented resource error capture into a new q.reserrors array
- Captures tag name and source URL for resource-related errors

## Concepts
- JavaScript error handling
- Resource error tracking
- Event listener interception
- QA instrumentation

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/qa_lib.py`

_Importance: 5 · Confidence: 1_
