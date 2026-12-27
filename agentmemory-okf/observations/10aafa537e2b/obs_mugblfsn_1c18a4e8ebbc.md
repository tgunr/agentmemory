---
type: file_edit
title: Replace str \| object with Union[str, object] in type annotation
description: hermes_constants.py ContextVar type hint compatibility fix
resource: agentmemory://observation/obs_mugblfsn_1c18a4e8ebbc
tags: ["Python type annotations", "typing.Union", "ContextVar", "Python version compatibility", "file_edit"]
timestamp: 2026-09-25T02:06:55.026928+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A patch updated the `_HERMES_HOME_OVERRIDE` ContextVar type hint in hermes_constants.py from the Python 3.10+ union syntax `str | object` to the backward-compatible `typing.Union[str, object]` form. The edit succeeded with clean lint output, likely to maintain compatibility with older Python interpreters.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- Changed `_HERMES_HOME_OVERRIDE` annotation from `ContextVar[str | object]` to `ContextVar[Union[str, object]]`
- Variable uses sentinel `_UNSET = object()` as its ContextVar default
- Patch applied successfully; lint status ok

## Concepts
- Python type annotations
- typing.Union
- ContextVar
- Python version compatibility

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
