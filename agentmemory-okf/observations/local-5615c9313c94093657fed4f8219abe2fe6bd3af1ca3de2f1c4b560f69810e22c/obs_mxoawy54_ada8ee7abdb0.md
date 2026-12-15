---
type: Error
title: browser_exec tool timeout
description: Execution of Python subprocess test failed due to timeout
resource: agentmemory://observation/obs_mxoawy54_ada8ee7abdb0
tags: ["tool timeout", "python subprocess", "browser automation", "error"]
timestamp: 2026-12-15T06:09:08.824269+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 3
confidence: 1
---
# Summary

An attempt to run a Python script via browser_exec failed because the 60-second execution window was exceeded. This prevents the verification of subprocess execution within the browser environment.

## Facts
- The tool 'browser_exec' timed out after 60 seconds.
- Input code was attempting to test Python subprocess execution with /bin/echo.
- The error message suggests increasing 'timeout_s' up to 1800 or splitting the work.

## Concepts
- tool timeout
- python subprocess
- browser automation

_Importance: 3 · Confidence: 1_
