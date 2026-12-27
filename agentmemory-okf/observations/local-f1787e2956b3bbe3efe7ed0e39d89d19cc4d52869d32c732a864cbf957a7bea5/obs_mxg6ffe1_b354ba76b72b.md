---
type: CommandRun
title: Background rsync completion check for pro.sparsebundle
description: Waits on remote host 10.1.2.1 for a concurrent rsync copy to finish, then verifies sparsebundle size and log
resource: agentmemory://observation/obs_mxg6ffe1_b354ba76b72b
tags: ["rsync over SSH", "sparsebundle (Apple Disk Image)", "background process polling", "SSH BatchMode", "commandrun"]
timestamp: 2026-12-09T13:41:23.497933+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

The agent started a background remote command that blocks until an ongoing rsync copy of the pro.sparsebundle image finishes on host 10.1.2.1, then reports completion, a log tail, and local backup sizes. This is used to confirm the backup/sync operation is fully complete before further work.

## Facts
- Background terminal session proc_26ea1cc59424 (pid 11416) launched with notify_on_complete; ran ~49,718 ms with exit code 0 and no error.
- Command SSHes as root to 10.1.2.1 using BatchMode=yes (no password prompt).
- Remote loop polls pgrep for "rsync -a --info=progress2 pro.sparsebundle" every 15 seconds until no such process remains.
- After rsync completes it echoes COPY_DONE, tails the last 300 bytes of /root/rsync-tm2.log, and runs du -sb /tank/backup/*.sparsebundle to report byte sizes.

## Concepts
- rsync over SSH
- sparsebundle (Apple Disk Image)
- background process polling
- SSH BatchMode

## Files
- `/root/rsync-tm2.log`
- `/tank/backup/*.sparsebundle`

_Importance: 4 · Confidence: 1_
