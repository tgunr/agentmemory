---
type: CommandRun
title: List all user crontabs on Proxmox VE host pve.local
description: SSH command enumerating crontabs for every system user
resource: agentmemory://observation/obs_mu1iy7uj_b5ac481648a1
tags: ["crontab", "cron jobs", "Scheduled Tasks / Cronjobs", "Proxmox VE", "commandrun"]
timestamp: 2026-09-14T17:36:15.920801+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 4
confidence: 1
---
# Summary

An SSH command audited all crontabs on the pve.local Proxmox VE host to discover scheduled tasks. It found sync-startup.sh running every 5 minutes for both davec and root, plus ipfailsafe-monitor every 2 minutes as root. Several network/firewall monitoring jobs exist but are commented out, and no other users have crontabs configured.

## Facts
- Command ran via SSH on pve.local as davec with sudo, timeout 30s, exit code 0
- Active crontab for davec: */5 * * * * /home/davec/.startup/scripts/sync-startup.sh
- Active crontab for root: */2 * * * * /root/bin/ipfailsafe-monitor and */5 * * * * /root/.startup/scripts/sync-startup.sh
- Commented-out root cron entries: /root/bin/network-monitor and duplicate /root/bin/fwfailsafe-monitor-nft
- Only root and davec users have crontabs; ~50+ other system users enumerated with none
- /etc/passwd was iterated to list all local user accounts

## Concepts
- crontab
- cron jobs
- Scheduled Tasks / Cronjobs
- Proxmox VE

## Files
- `/etc/passwd`

_Importance: 4 · Confidence: 1_
