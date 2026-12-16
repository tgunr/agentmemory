---
type: CommandRun
title: Remote rsync status check via SSH
description: Inspecting rsync progress for sparsebundle backups
resource: agentmemory://observation/obs_mxkrsd4b_96c3dd39302a
tags: ["rsync", "sparsebundle", "SSH remote execution", "backup monitoring", "commandrun"]
timestamp: 2026-12-12T18:50:23.723314+00:00
source: agentmemory
session_id: local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45
importance: 4
confidence: 1
---
# Summary

A remote command was executed via SSH to monitor an ongoing rsync operation for a Time Machine sparsebundle. The output indicates the transfer is nearly or fully complete, with disk usage stats for the backup directory provided.

## Facts
- The rsync process for 'pro.sparsebundle' appears to be at 100% completion based on log output.
- Log entries show transfer speeds of approximately 224.86MB/s.
- The size of /tank/backup/pro.sparsebundle is approximately 572.5 GB.
- The size of /tank/backup/iMacM1.sparsebundle is approximately 445.3 GB.

## Concepts
- rsync
- sparsebundle
- SSH remote execution
- backup monitoring

## Files
- `/root/rsync-tm2.log`
- `/tank/backup/iMacM1.sparsebundle`
- `/tank/backup/pro.sparsebundle`

_Importance: 4 · Confidence: 1_
