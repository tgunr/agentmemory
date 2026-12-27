---
type: CommandRun
title: SMB performance benchmark on /Volumes/AI/agentmemory
description: Sequential write, directory listing, and stat latency tests via SMB mount
resource: agentmemory://observation/obs_mu6y30i1_5e5c43e2cea4
tags: ["SMB file share benchmark", "dd sequential write throughput", "stat syscall latency", "macOS SMB mount performance", "commandrun"]
timestamp: 2026-09-18T12:38:44.807214+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Ran an SMB performance benchmark against a macOS-mounted SMB share to measure sequential write throughput (~54 MB/s for 50MB) and metadata operation latency (directory listing and 20 stat calls averaging ~29ms each). The command was auto-approved despite a delete-in-root-path flag, and the temporary benchmark file was cleaned up after the write test.

## Facts
- 50MB sequential write via dd: 52428800 bytes transferred in 0.970112 secs (~54.0 MB/s), real time 1.013s
- Directory listing (ls -f) of observations folder completed
- 20 stat operations on README.md: real 0.584s, user 0.020s, sys 0.039s (~29ms per stat)
- Benchmark file (.bench50) removed after write test
- Exit code 0, no error; command flagged for delete in root path and auto-approved by smart approval
- Target path: /Volumes/AI/agentmemory/agentmemory-okf/

## Concepts
- SMB file share benchmark
- dd sequential write throughput
- stat syscall latency
- macOS SMB mount performance

## Files
- `/Volumes/AI/agentmemory/.bench50`
- `/Volumes/AI/agentmemory/agentmemory-okf/observations`
- `/Volumes/AI/agentmemory/agentmemory-okf/README.md`

_Importance: 5 · Confidence: 1_
