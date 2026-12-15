---
type: CommandRun
title: Delete Time Machine backup
description: Executing tmutil to remove a specific backup snapshot
resource: agentmemory://observation/obs_mwz810fa_27cb2c73b03c
tags: ["Time Machine", "tmutil", "macOS backup management", "commandrun"]
timestamp: 2026-11-27T16:54:05.158185+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to manually delete a specific Time Machine backup from the local volume. The operation completed successfully without errors.

## Facts
- Command used: sudo tmutil delete -d "/Volumes/Time Machine" -t "2026-09-19-053126"
- Result: 1 backup successfully deleted
- Exit code: 0

## Concepts
- Time Machine
- tmutil
- macOS backup management

## Files
- `/Volumes/Time Machine`

_Importance: 4 · Confidence: 1_
