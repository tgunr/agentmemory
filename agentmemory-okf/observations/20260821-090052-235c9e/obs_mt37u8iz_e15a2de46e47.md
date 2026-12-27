---
type: CommandRun
title: Python process listening on localhost:57206
description: lsof inspection of PID 46922
resource: agentmemory://observation/obs_mt37u8iz_e15a2de46e47
tags: ["lsof", "process inspection", "TCP listening socket", "localhost port", "commandrun"]
timestamp: 2026-08-21T17:21:04.424092+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A terminal command used lsof to inspect open files and listening sockets of process 46922. The only result was a python3.1 process (user davec) listening on TCP localhost:57206; no matches were found for methods_tools, cli.py, or run.py among its open files.

## Facts
- PID 46922 is python3.1 owned by user davec
- Process listens on TCP localhost:57206 via IPv4 file descriptor 28u
- Grep for methods_tools, cli.py, or run.py in open files returned no matches
- Command exited with code 0 and no error

## Concepts
- lsof
- process inspection
- TCP listening socket
- localhost port

_Importance: 3 · Confidence: 1_
