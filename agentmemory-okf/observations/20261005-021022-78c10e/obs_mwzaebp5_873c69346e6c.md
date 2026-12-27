---
type: FileRead
title: Read uvicorn server.py socket startup code
description: lines 135-184 of uvicorn/server.py in imgtagplus venv
resource: agentmemory://observation/obs_mwzaebp5_873c69346e6c
tags: ["uvicorn server", "socket handling", "UNIX domain socket", "asyncio create_server", "fileread"]
timestamp: 2026-11-27T18:00:25.529980+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

Read a segment of uvicorn's server.py showing how the server creates listening sockets depending on configuration: pre-opened sockets (used under Gunicorn), file descriptors, UNIX domain sockets, or the default host/port binding. The read was truncated at line 184 and requires a follow-up offset to see the rest of the file.

## Facts
- Tool read_file called on /Users/davec/Desktop/DXF/imgtagplus/.venv/lib/python3.14/site-packages/uvicorn/server.py with offset=135, limit=50
- File is 356 lines total, 13705 bytes; output truncated, hint suggests offset=185 to continue
- Code covers three socket paths: explicit sockets list (Gunicorn workers, Windows socket sharing via sock.share/fromshare), existing file descriptor via socket.fromfd(AF_UNIX), and UNIX domain socket with chmod permissions
- Standard host/port case begins at line 179 with loop.create_server(create_protocol, host=config.host, ...)
- Call status ok, duration 15ms, no error

## Concepts
- uvicorn server
- socket handling
- UNIX domain socket
- asyncio create_server

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/lib/python3.14/site-packages/uvicorn/server.py`

_Importance: 3 · Confidence: 1_
