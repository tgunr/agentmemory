---
type: CommandRun
title: Check Time Machine backup status
description: tmutil status filtered for Running, Percent, BackupPhase, bytesCopied, totalBytes
resource: agentmemory://observation/obs_mxgp7oso_9e2d71be7076
tags: ["Time Machine backup", "tmutil", "commandrun"]
timestamp: 2026-12-09T22:27:15.144697+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 2
confidence: 1
---
# Summary

A Time Machine backup is currently running and is in the FindingChanges phase. No percent/bytes progress details were present in the filtered output.

## Facts
- Command: tmutil status | grep -E "Running|Percent|BackupPhase|bytesCopied|totalBytes" | head -8
- Exit code: 0
- BackupPhase = FindingChanges
- Running = 1 (backup in progress)

## Concepts
- Time Machine backup
- tmutil

_Importance: 2 · Confidence: 1_
