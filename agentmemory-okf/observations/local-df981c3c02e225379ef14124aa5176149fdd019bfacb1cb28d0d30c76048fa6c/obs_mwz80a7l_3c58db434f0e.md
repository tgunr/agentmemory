---
type: CommandRun
title: Deleted Time Machine backup via tmutil
description: Backup 2026-08-22-071501 removed from /Volumes/Time Machine
resource: agentmemory://observation/obs_mwz80a7l_3c58db434f0e
tags: ["tmutil", "Time Machine backup deletion", "macOS backup management", "commandrun"]
timestamp: 2026-11-27T16:53:31.185381+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 4
confidence: 1
---
# Summary

The terminal ran tmutil to delete one Time Machine backup snapshot dated 2026-08-22-071501 from /Volumes/Time Machine. The command succeeded in 493ms with exit code 0 and output "1 backups deleted". This is a routine backup pruning operation on macOS.

## Facts
- Command: sudo tmutil delete -d "/Volumes/Time Machine" -t "2026-08-22-071501" 2>&1
- Output: "1 backups deleted", exit code 0, no error
- Duration: 493 ms
- Task ID: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c

## Concepts
- tmutil
- Time Machine backup deletion
- macOS backup management

## Files
- `/Volumes/Time Machine`

_Importance: 4 · Confidence: 1_
