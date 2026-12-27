---
type: CommandRun
title: Search for syncoid systemd unit files returned no results
description: Ran find on /etc/systemd/system for *syncoid* with exit code 1
resource: agentmemory://observation/obs_mvdxmu62_7bd26e5342a6
tags: ["systemd unit files", "syncoid", "ZFS replication", "find command", "commandrun"]
timestamp: 2026-10-18T14:40:15.670140+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 2
confidence: 1
---
# Summary

A terminal command searched /etc/systemd/system for any syncoid-related systemd unit files using a wildcard pattern. The search returned no matches and exited with code 1, suggesting either no syncoid service/timer units are installed or some directories were inaccessible during the scan.

## Facts
- Command: find /etc/systemd/system -name "*syncoid*" 2>/dev/null
- Exit code: 1; output empty; error null
- Working directory: /Users/davec/.hermes/profiles/systems/workspace/pveroot
- Exit code meaning: Some directories were inaccessible (partial results may still be valid)

## Concepts
- systemd unit files
- syncoid
- ZFS replication
- find command

## Files
- `/etc/systemd/system`

_Importance: 2 · Confidence: 1_
