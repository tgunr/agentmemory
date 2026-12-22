---
type: CommandRun
title: Samba smbd file descriptor leak detected on remote host
description: SSH to root@10.1.2.1; one smbd client from 10.1.2.7 holds 16417 fds
resource: agentmemory://observation/obs_mw7xn4sj_b81332bae3e7
tags: ["file descriptor leak", "Samba smbd", "/proc/$p/fd monitoring", "commandrun"]
timestamp: 2026-11-08T14:33:34.720477+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 7
confidence: 1
---
# Summary

An SSH command inspected smbd processes on host 10.1.2.1 by counting /proc/$p/fd entries. The output reveals a severe file descriptor leak: smbd client PID 122909 serving IP 10.1.2.7 has 16417 open fds, orders of magnitude higher than normal Samba processes. This indicates a client connection is not closing file descriptors, risking exhaustion of the system fd limit.

## Facts
- PID 122909 (smbd: client [10.1.2.7]) has 16417 open file descriptors, far above other processes
- Main smbd process PID 50073 has 46 fds; smbd-scavenger PID 64220 has 43 fds
- smbd client from 192.168.88.128 (PID 50494) has 31 fds
- Command ran successfully with exit_code 0 via BatchMode SSH with 30s timeout
- Top consumers list confirms 122909 smbd[10.1.2.7] leads with 16417 fds

## Concepts
- file descriptor leak
- Samba smbd
- /proc/$p/fd monitoring

## Files
- `/proc/122909/fd`
- `/proc/50073/fd`

_Importance: 7 · Confidence: 1_
