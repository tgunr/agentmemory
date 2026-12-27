---
type: CommandRun
title: E2E test failed with subprocess.STUB AttributeError
description: imgtagplus-fork e2e_run.py exited with code 1
resource: agentmemory://observation/obs_muqjo8g7_0a87cd5944b3
tags: ["end-to-end testing", "Python AttributeError", "subprocess mocking", "commandrun"]
timestamp: 2026-10-02T05:50:44.164956+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

An end-to-end test script in the imgtagplus-fork project failed while attempting to start a server process. The failure was caused by an invalid attribute reference subprocess.STUB in /tmp/e2e_run.py, resulting in exit code 1. An SSH tunnel was already running and the process wait timeout was clamped from 420s to the configured 180s limit.

## Facts
- Command: cd /Users/davec/Desktop/DXF/imgtagplus-fork && .venv/bin/python /tmp/e2e_run.py
- Exit code: 1
- Error: AttributeError: module 'subprocess' has no attribute 'STUB' at /tmp/e2e_run.py line 48
- SSH tunnel already running (PID 21802)
- macOS 27.0, BuildVersion 26A428
- Requested wait 420s clamped to 180s
- E2E-EXIT=1

## Concepts
- end-to-end testing
- Python AttributeError
- subprocess mocking

## Files
- `/tmp/e2e_run.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 4 · Confidence: 1_
