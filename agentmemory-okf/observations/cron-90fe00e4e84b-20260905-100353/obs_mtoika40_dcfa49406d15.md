---
type: FileRead
title: Read backup-check-monthly.py monitoring script
description: /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
resource: agentmemory://observation/obs_mtoika40_dcfa49406d15
tags: ["backup monitoring", "ZFS health check", "SSH remote execution", "macOS notification (osascript)", "himalaya email client", "fileread"]
timestamp: 2026-09-05T15:04:25.388020+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

Read the monthly backup monitoring script which orchestrates SSH-based health checks against a Proxmox host (pve.root) and an offsite rsync.net pool. It aggregates ZFS/sanoid/syncoid status and tank pool health, then surfaces results through macOS alerts and himalaya email. The content was truncated mid-send_email function.

## Facts
- Python 3 script that performs monthly backup system checks for pve.root
- Checks sanoid.timer status and latest ZFS autosnapshots via SSH on pve.root
- Checks syncoid recent logs, CRITICAL errors, and in-progress runner jobs
- Checks tank zpool health and verifies existence of tank/dpool, tank/alpha/media, tank/alpha/sites parents
- Checks rsync.net offsite storage via SSH to syncoid.polymicro.net using root@ and id_rsa.pve.root key
- Sends macOS notifications via osascript display alert and email via himalaya (truncated)

## Concepts
- backup monitoring
- ZFS health check
- SSH remote execution
- macOS notification (osascript)
- himalaya email client

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_
