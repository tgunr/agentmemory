---
type: CommandRun
title: Remote /data1 probe failed via nested SSH
description: Diagnostics ran through SSH to 10.1.2.1 then to syncoid.polymicro.net
resource: agentmemory://observation/obs_mw53er1z_bbfc950b5648
tags: ["SSH", "nested SSH", "filesystem inspection", "write probe", "/data1", "syncoid", "findmnt", "commandrun"]
timestamp: 2026-11-06T14:51:42.835458+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 3
confidence: 1
---
# Summary

A nested SSH diagnostic attempted to inspect mounts and test /data1 writability on syncoid.polymicro.net. The target lacked findmnt and did not expose /data1, so the write probe failed. This indicates /data1 is not present or accessible at that path in the checked environment.

## Facts
- The command used nested SSH: first to root@10.1.2.1, then to root@syncoid.polymicro.net.
- findmnt was unavailable on the target, producing "sh: findmnt: not found", so mount source and space details were not retrieved.
- The root directory listing included .snap and .sujournal plus standard system directories, but did not show /data1.
- No .snaps entries were found under / or /data1, and /data1 did not exist.
- touch /data1/.probe failed with "No such file or directory", so writability of /data1 could not be tested.
- The command exited with code 1.
- The command was flagged for delete in root path and auto-approved by smart approval.

## Concepts
- SSH
- nested SSH
- filesystem inspection
- write probe
- /data1
- syncoid
- findmnt

## Files
- `/data1`

_Importance: 3 · Confidence: 1_
