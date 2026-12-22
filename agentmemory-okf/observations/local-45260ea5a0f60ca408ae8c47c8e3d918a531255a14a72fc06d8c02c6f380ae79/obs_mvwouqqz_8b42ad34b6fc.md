---
type: CommandRun
title: lsof inspection of python3.1 processes and unix sockets
description: Diagnostic check of PIDs 41046 and 75292 file descriptors
resource: agentmemory://observation/obs_mvwouqqz_8b42ad34b6fc
tags: ["lsof", "unix domain sockets", "process file descriptor inspection", "IPC", "commandrun"]
timestamp: 2026-10-31T17:42:05.287182+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

A terminal command used lsof to inspect open file descriptors for two processes. PID 41046, a python3.1 process, shows extensive unix domain socket activity including Hermes gateway sockets, indicating inter-process communication. PID 75292 has 17 open file descriptors but no unix sockets were listed, and the diagnostic completed successfully.

## Facts
- PID 41046 is python3.1 owned by user davec
- PID 41046 holds unix domain socket /Users/davec/.hermes/gateway.sock (fd 3u)
- PID 41046 holds /Users/davec/.hermes/state/gateway.loop-tick.41046.sock (fd 259u)
- PID 41046 has multiple paired unix socket connections across fds 8/9, 64/65, 77, 280/281/282/286, 291/292
- PID 75292 has exactly 17 total open file descriptors per wc -l
- lsof unix socket listing for PID 75292 returned no visible entries under head
- Command completed with exit code 0 and no error

## Concepts
- lsof
- unix domain sockets
- process file descriptor inspection
- IPC

## Files
- `/Users/davec/.hermes/gateway.sock`
- `/Users/davec/.hermes/state/gateway.loop-tick.41046.sock`

_Importance: 3 · Confidence: 1_
