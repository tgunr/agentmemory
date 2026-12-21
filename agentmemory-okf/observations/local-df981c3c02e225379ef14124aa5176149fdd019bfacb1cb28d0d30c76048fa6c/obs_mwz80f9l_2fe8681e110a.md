---
type: CommandRun
title: Deleted Time Machine backup via tmutil
description: macOS terminal command removed one backup snapshot from external volume
resource: agentmemory://observation/obs_mwz80f9l_2fe8681e110a
tags: ["tmutil", "Time Machine backup deletion", "macOS terminal administration", "commandrun"]
timestamp: 2026-11-27T16:53:37.737864+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 5
confidence: 1
---
# Summary

A terminal command executed via tmutil successfully deleted one Time Machine backup snapshot dated 2026-08-29-102147 from the "/Volumes/Time Machine" volume. The operation completed with exit code 0 in 3408ms, confirming the backup removal.

## Facts
- Command: sudo tmutil delete -d "/Volumes/Time Machine" -t "2026-08-29-102147" 2&1
- Duration: 3408 ms, exit code: 0
- Tool output: "1 backups deleted"
- Task ID: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c

## Concepts
- tmutil
- Time Machine backup deletion
- macOS terminal administration

## Files
- `/Volumes/Time Machine`

_Importance: 5 · Confidence: 1_
