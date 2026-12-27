---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails via himalaya
description: Terminal command read messages 370020 and 370019
resource: agentmemory://observation/obs_mxzxmsq8_a21a06adaa2f
tags: ["Sanoid/Syncoid monitoring", "himalaya email client", "ZFS snapshot replication", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T09:30:34.352866+00:00
source: agentmemory
session_id: local-2210934a8cd1dfa88628362acd5a31317ba52844e0aab50c2003c3234c95c77d
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read two Sanoid/Syncoid monitoring emails. The first email reported critical errors in syncoid logs on pve, while the second warned that multiple destinations are inaccessible and snapshots are missing on tank datasets. The command executed successfully with no errors.

## Facts
- Command used himalaya to read email message 370020 with subject "Sanoid/Syncoid Monitoring: Critical Issues"
- Message 370020 reports errors found in recent syncoid logs on pve
- Command used himalaya to read email message 370019 with subject "Sanoid/Syncoid Monitoring: Warnings"
- Message 370019 reports inaccessible destinations on syncoid.polymicro.net and missing snapshots on tank datasets
- Command completed successfully with exit code 0 after 2650ms

## Concepts
- Sanoid/Syncoid monitoring
- himalaya email client
- ZFS snapshot replication
- terminal command execution

_Importance: 5 · Confidence: 1_
