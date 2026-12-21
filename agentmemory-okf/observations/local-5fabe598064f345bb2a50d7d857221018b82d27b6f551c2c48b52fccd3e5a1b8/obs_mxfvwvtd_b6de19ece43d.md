---
type: CommandRun
title: Disk and memory directory usage check on macOS
description: Terminal diagnostic checked filesystem capacity, .hermes size, and large memory log files
resource: agentmemory://observation/obs_mxfvwvtd_b6de19ece43d
tags: ["disk usage monitoring", "filesystem capacity", "agent memory logging", "macOS", "log file management", "commandrun"]
timestamp: 2026-12-09T08:47:02.161878+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 4
confidence: 1
---
# Summary

The agent ran a disk and memory usage diagnostic on a macOS system to check filesystem capacity and locate large agent memory log files. The root and data volumes have ample free space, while the ~/.hermes directory occupies 29G and contains a 12MB agent memory observer debug log. This indicates memory logging is active and consuming significant disk space.

## Facts
- Command: df -h / /System/Volumes/Data; du -sh ~/.hermes; find for large agent memory logs (*agentmemory* or *memory*.log over 5M)
- Root filesystem /dev/disk3s1s1: 1.8Ti total, 13Gi used, 944Gi available, 2% capacity
- Data volume /dev/disk3s5: 1.8Ti total, 883Gi used, 944Gi available, 49% capacity
- ~/.hermes directory size: 29G
- Large memory log found: /Users/davec/.hermes/agentmemory_observer_debug.log (12M, Dec 9 02:46)
- Command exit code: 0, no errors

## Concepts
- disk usage monitoring
- filesystem capacity
- agent memory logging
- macOS
- log file management

## Files
- `/Users/davec/.hermes/agentmemory_observer_debug.log`
- `~/.hermes`

_Importance: 4 · Confidence: 1_
