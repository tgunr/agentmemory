---
type: Error
title: Python script execution timeout
description: Attempting to run /tmp/test_hermes.py via subprocess
resource: agentmemory://observation/obs_msc02f1w_ffae043ade09
tags: ["subprocess timeout", "python virtualenv", "TimeoutExpired", "error"]
timestamp: 2026-08-02T16:13:42.446525+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 3
confidence: 1
---
# Summary

An attempt was made to execute a Python script located at /tmp/test_hermes.py using a specific virtual environment. The process exceeded the 120-second timeout threshold, causing the execution to fail with a TimeoutExpired error.

## Facts
- The subprocess call to /Users/davec/.hermes/hermes-agent/venv/bin/python /tmp/test_hermes.py timed out.
- The timeout limit was set to 120 seconds.
- The error raised was subprocess.TimeoutExpired.

## Concepts
- subprocess timeout
- python virtualenv
- TimeoutExpired

## Files
- `/tmp/test_hermes.py`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 3 · Confidence: 1_
