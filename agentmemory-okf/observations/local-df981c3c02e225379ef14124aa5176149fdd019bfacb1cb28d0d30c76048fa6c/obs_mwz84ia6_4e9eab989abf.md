---
type: CommandRun
title: Trigger Time Machine Backup
description: Running system backup via tmutil
resource: agentmemory://observation/obs_mwz84ia6_4e9eab989abf
tags: ["Time Machine", "tmutil", "macOS backup", "sudo", "commandrun"]
timestamp: 2026-11-27T16:56:48.270393+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 2
confidence: 1
---
# Summary

The user triggered a manual Time Machine backup using the tmutil command. The operation was successful and authorized via sudo approval.

## Facts
- Command executed: sudo tmutil startbackup --auto
- Exit code: 0
- Command required and received user approval for sudo privileges

## Concepts
- Time Machine
- tmutil
- macOS backup
- sudo

_Importance: 2 · Confidence: 1_
