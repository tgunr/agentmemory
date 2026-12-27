---
type: FileRead
title: Read web_server_lifecycle.py process watchdog module
description: First 60 of 487 lines showing parent death watchdog and port-conflict preflight logic
resource: agentmemory://observation/obs_mufcy5jg_013e28b6872b
tags: ["process lifecycle watchdog", "/proc stat parsing", "Windows API ctypes", "fail-safe error handling", "fileread"]
timestamp: 2026-09-24T09:57:01.705334+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Read the beginning of web_server_lifecycle.py, which implements serve-process lifecycle management including a parent death watchdog. The _process_start_marker function creates cross-runtime process incarnation markers using /proc/{pid}/stat on Linux and kernel32 ctypes calls on Windows, with fail-safe error handling that distinguishes absent processes from other failures. The file is 487 lines total and only the first 60 were returned.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/web_server_lifecycle.py
- Module docstring: Serve-process lifecycle covering parent death watchdog, port-conflict preflight, READY announcement, browser open, trusted proxies
- Function _process_start_marker(pid) returns cross-runtime process incarnation marker using /proc/{pid}/stat on Linux and kernel32 ctypes on Windows
- Linux implementation parses /proc/{pid}/stat field 22 (starttime) after splitting on final ')' in comm field
- Windows implementation uses OpenProcess with PROCESS_QUERY_LIMITED_INFORMATION and GetProcessTimes via ctypes
- Error handling raises ProcessLookupError for absent processes and OSError for other failures to fail safe
- File is truncated; reading showed lines 1-60 of 487 total lines, 19538 bytes

## Concepts
- process lifecycle watchdog
- /proc stat parsing
- Windows API ctypes
- fail-safe error handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_lifecycle.py`

_Importance: 3 · Confidence: 1_
