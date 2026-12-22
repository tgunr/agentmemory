---
type: FileRead
title: Read first 40 lines of imgtagplus/server.py
description: FastAPI server file, truncated at line 40 of 580
resource: agentmemory://observation/obs_muokjwo1_196fed8c1747
tags: ["FastAPI server", "Server-Sent Events", "background tagging job", "fileread"]
timestamp: 2026-09-30T20:39:49.535312+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

Read the header of imgtagplus/server.py, revealing a FastAPI backend that runs one background tagging job at a time and streams logs/progress to the frontend via Server-Sent Events. The JobCancelledError class is deliberately based on BaseException so user-requested stops are not caught by the generic exception handler in app.run. The file is 580 lines and only the first 40 were shown.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
- File size: 21530 bytes, total lines: 580, truncated at line 40
- Server is a FastAPI app for the local ImgTagPlus web UI
- Keeps a single background tagging job alive at a time
- Mirrors logs/progress to browser via Server-Sent Events (SSE)
- JobCancelledError inherits from BaseException to avoid being swallowed by app.run's except Exception handler
- Imports from imgtagplus.app, logger, metadata, profiler, scanner modules

## Concepts
- FastAPI server
- Server-Sent Events
- background tagging job

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
