---
type: Error
title: FileNotFoundError listing agentmemory-bridge.log
description: Python code attempted os.listdir on a nonexistent file path
resource: agentmemory://observation/obs_mtsvtd9l_6dc84fd64fbd
tags: ["FileNotFoundError", "Python os.listdir", "directory vs file path confusion", "error"]
timestamp: 2026-09-08T16:26:29.087266+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 2
confidence: 1
---
# Summary

A Python cell tried to list the contents of /home/davec/.hermes/agentmemory-bridge.log using os.listdir, but the path does not exist and is not a directory anyway. The error was caught and returned by the Hermes kernel runner; no stdout was produced besides the traceback.

## Facts
- Code called os.listdir("/home/davec/.hermes/agentmemory-bridge.log") three times redundantly
- Error: FileNotFoundError [Errno 2] No such file or directory: '/home/davec/.hermes/agentmemory-bridge.log'
- The path refers to a file, not a directory, and does not exist
- Kernel execution_count was 5, reused: true, remote: true
- Duration: 14.76 seconds, stdout captured 402 bytes

## Concepts
- FileNotFoundError
- Python os.listdir
- directory vs file path confusion

## Files
- `/home/davec/.hermes/agentmemory-bridge.log`

_Importance: 2 · Confidence: 1_
