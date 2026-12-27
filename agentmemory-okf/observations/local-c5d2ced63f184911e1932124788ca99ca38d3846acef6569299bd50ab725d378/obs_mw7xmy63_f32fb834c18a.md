---
type: CommandRun
title: SSH diagnostics on 10.1.2.1 for AIO, memory, and smbd FD limits
description: Remote check of kernel AIO usage, memory, Samba smbd processes, and nofile limits
resource: agentmemory://observation/obs_mw7xmy63_f32fb834c18a
tags: ["Linux AIO limits", "Samba smbd", "systemd LimitNOFILE", "file descriptor limits", "SSH BatchMode diagnostics", "commandrun"]
timestamp: 2026-11-08T14:33:26.136155+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 3
confidence: 1
---
# Summary

A remote SSH diagnostic was run to assess async I/O, memory, and Samba smbd file-descriptor headroom on 10.1.2.1. The host has low AIO usage and ample available memory, while the smbd process limit is slightly above the systemd default. These measurements are useful for evaluating descriptor pressure and async I/O capacity.

## Facts
- SSH command ran with a 30-second timeout, BatchMode=yes, and ConnectTimeout=5 to root@10.1.2.1; exit code 0.
- AIO usage: aio-nr=1792 and aio-max-nr=1048576.
- Memory: total 209404 MB, used 97490 MB, free 78642 MB, shared 290 MB, buff/cache 35058 MB, available 111914 MB; swap 0.
- smbd process count was 6.
- Oldest/main smbd process Max open files was 16424 soft and 16424 hard.
- systemd reports smbd LimitNOFILE=16384.
- /proc/sys/fs/file-nr reported 45226 0 9223372036854775807.

## Concepts
- Linux AIO limits
- Samba smbd
- systemd LimitNOFILE
- file descriptor limits
- SSH BatchMode diagnostics

_Importance: 3 · Confidence: 1_
