---
type: CommandRun
title: triage_filter.py fails with AttributeError on str.get
description: python3 /tmp/triage_filter.py exited with code 1 after 171ms
resource: agentmemory://observation/obs_mxwqzi1i_53ffbf2296cb
tags: ["Python AttributeError", "type mismatch str vs dict", "script execution failure", "commandrun"]
timestamp: 2026-12-21T04:01:11.190670+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 4
confidence: 1
---
# Summary

A terminal command ran /tmp/triage_filter.py but crashed because variable e was a string rather than a dict when .get("date", "") was called on line 21. The process exited with code 1 after 171ms, indicating a type assumption bug in the triage filter script where a value expected to be a mapping was actually a string.

## Facts
- Command executed: cd /tmp && python3 /tmp/triage_filter.py
- Error: AttributeError: 'str' object has no attribute 'get' at line 21 of /tmp/triage_filter.py
- Failing statement: d = e.get("date", "") where e is a str instead of a dict
- Exit code: 1, duration: 171 ms, tool_call_id: call_78a5e04ef564c14d9fb9caac

## Concepts
- Python AttributeError
- type mismatch str vs dict
- script execution failure

## Files
- `/tmp/triage_filter.py`

_Importance: 4 · Confidence: 1_
