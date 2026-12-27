---
type: CommandRun
title: Raised smbd fd limit and killed fd-hog worker via SSH
description: root@10.1.2.1, BatchMode, auto-approved
resource: agentmemory://observation/obs_mw7xwvym_9e94ccc7fd79
tags: ["file descriptor limit", "smbd", "systemd drop-in override", "prlimit", "fd hog cleanup", "commandrun"]
timestamp: 2026-11-08T14:41:09.835979+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

An SSH command to root@10.1.2.1 persistently raised the smbd file descriptor limit to 262144 via a systemd drop-in, applied it live to the running master process (PID 50073), and killed one worker (PID 149292) that was consuming 16417 fds. Post-cleanup, remaining smbd processes use far fewer fds (31-46), and the max open files limit is confirmed at 262144.

## Facts
- SSH ran on root@10.1.2.1 with BatchMode=yes, ConnectTimeout=5, timeout 60s
- Created systemd override /etc/systemd/system/smbd.service.d/20-nofile.conf with LimitNOFILE=262144 and ran daemon-reload
- Applied prlimit --nofile=262144:262144 to smbd MainPID 50073; confirmed "Max open files 262144"
- Killed smbd worker PID 149292 with 16417 open fds (fd hog, smbd: client [10.1.2.7])
- After cleanup, top smbd PIDs show 46, 43, 42, 31 fds respectively
- Exit code 0; command flagged for overwriting system config and auto-approved

## Concepts
- file descriptor limit
- smbd
- systemd drop-in override
- prlimit
- fd hog cleanup

## Files
- `/etc/systemd/system/smbd.service.d/20-nofile.conf`

_Importance: 5 · Confidence: 1_
