---
type: CommandRun
title: Removed pre-resync backup archives on remote tank
description: SSH cleanup of /tank/backup/*.pre-resync-202612090740
resource: agentmemory://observation/obs_mxgpglq4_5d96fe987210
tags: ["backup cleanup", "SSH remote administration", "sparsebundle", "commandrun"]
timestamp: 2026-12-09T22:34:11.068437+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

Cleaned up pre-resync-202612090740 backup artifacts on the remote /tank/backup volume. Two sparsebundle backups (iMacM1 and pro) remain intact, and the volume reports 6.9T used with 808G free.

## Facts
- Deleted /tank/backup/*.pre-resync-202612090740 via SSH on root@10.1.2.1
- Remaining contents: iMacM1.sparsebundle and pro.sparsebundle
- Disk usage after cleanup: 6.9T used, 808G available, 6.1T total, 12% used on /tank/backup
- Command auto-approved by smart approval (delete in root path flagged)

## Concepts
- backup cleanup
- SSH remote administration
- sparsebundle

## Files
- `/tank/backup`

_Importance: 4 · Confidence: 1_
