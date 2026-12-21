---
type: Error
title: execute_code blocked from modifying server.py sandbox logic
description: post_tool_call hook attempted to strip _assert_sandbox calls and sandbox flag
resource: agentmemory://observation/obs_muptwt94_eb5e4e603056
tags: ["sandbox enforcement removal", "execute_code policy block", "single-query mode restriction", "error"]
timestamp: 2026-10-01T17:49:34.353786+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

An execute_code tool invocation was blocked before running. The script would have edited imgtagplus/server.py to remove _assert_sandbox call sites and the sandbox field from the /api/images response, effectively disabling sandbox enforcement. Because it runs in unattended single-query mode, the tool refused execution and no modifications occurred.

## Facts
- Target file: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Code intended to remove lines containing only _assert_sandbox(...) call sites via regex
- Code intended to remove "sandbox": not FFSA_ENABLED, from /api/images JSON response
- Execution was BLOCKED by policy: arbitrary local Python not allowed in single-query/unattended mode
- tool_calls_made: 0, duration_seconds: 0, no file changes were made

## Concepts
- sandbox enforcement removal
- execute_code policy block
- single-query mode restriction

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
