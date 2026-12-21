---
type: Error
title: EventKit import failed in Python 3.11 macOS interpreter
description: Checking pyobjc availability for Calendar/EventKit access
resource: agentmemory://observation/obs_mvzfnpfe_9cf447e70f02
tags: ["pyobjc", "EventKit", "ModuleNotFoundError", "macOS aarch64 Python interpreter", "error"]
timestamp: 2026-11-02T15:47:58.967156+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 4
confidence: 1
---
# Summary

The agent probed whether the macOS CPython 3.11.11 aarch64 interpreter had pyobjc installed for EventKit/Foundation access. The import failed, indicating Calendar/EventKit functionality is unavailable in that environment unless pyobjc is installed.

## Facts
- Command used /Users/davec/.local/share/uv/python/cpython-3.11.11-macos-aarch64-none/bin/python3.11
- Attempted 'import EventKit, Foundation' and printed pyobjc ok if successful
- Result: ModuleNotFoundError: No module named 'EventKit'
- Terminal reported exit_code 0 despite traceback; duration 0.15s; kernel execution_count 12 reused

## Concepts
- pyobjc
- EventKit
- ModuleNotFoundError
- macOS aarch64 Python interpreter

## Files
- `/Users/davec/.local/share/uv/python/cpython-3.11.11-macos-aarch64-none/bin/python3.11`

_Importance: 4 · Confidence: 1_
