---
type: CommandRun
title: lsof inspects process 81929 network and unix sockets
description: Terminal command run to list open file descriptors for PID 81929
resource: agentmemory://observation/obs_mxw1l1ju_90fd5868ce97
tags: ["lsof", "network socket inspection", "unix domain socket", "process file descriptors", "commandrun"]
timestamp: 2026-12-20T16:10:06.234388+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to inspect open network and IPC file descriptors for process 81929. The output reveals that python3.1 (user davec) is listening on TCP localhost:52060 and has an active unix domain socket. The command completed successfully with exit code 0 in 485ms.

## Facts
- Command: lsof -p 81929 2>/dev/null | grep -E "TCP|UDP|unix|FIFO|PIPE" | head -20
- Process 81929 is python3.1 owned by user davec
- IPv4 TCP socket listening on localhost:52060 (fd 11u)
- Unix domain socket present (fd 13u)
- Exit code 0, no error, duration 485ms

## Concepts
- lsof
- network socket inspection
- unix domain socket
- process file descriptors

## Files
- `/proc/81929/fd`

_Importance: 3 · Confidence: 1_
