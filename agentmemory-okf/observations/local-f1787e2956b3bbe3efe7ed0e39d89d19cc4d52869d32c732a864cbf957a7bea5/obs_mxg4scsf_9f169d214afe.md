---
type: CommandRun
title: Failed SSH unmount of Time Machine volume on pro.local
description: Remote command to disable Spotlight, kill process, and unmount SMB Time Machine share failed
resource: agentmemory://observation/obs_mxg4scsf_9f169d214afe
tags: ["SSH remote execution", "Time Machine SMB network volume", "mdutil Spotlight indexing", "umount Operation not permitted", "commandrun"]
timestamp: 2026-12-09T12:55:27.423329+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command to pro.local attempted to disable Spotlight indexing, kill process 387, and unmount a SMB Time Machine backup volume. Both mdutil and umount failed—the path could not be resolved and the unmount was not permitted—leaving the volume still mounted (grep count = 1). The command chain returned exit code 1, indicating the cleanup operation did not complete successfully.

## Facts
- SSH to pro.local with BatchMode=yes and ConnectTimeout=15
- Target path: /Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine
- mdutil -i off failed: "could not resolve path"
- umount failed: "Operation not permitted" with exit=1
- mount | grep -c timemachine returned 1, volume remains mounted
- Command chain duration: 14429ms, tool timeout: 180s
- Kill process 387 attempted via sudo -n kill -9

## Concepts
- SSH remote execution
- Time Machine SMB network volume
- mdutil Spotlight indexing
- umount Operation not permitted

_Importance: 5 · Confidence: 1_
