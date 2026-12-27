---
type: CommandRun
title: Checked Proxmox host for hermes/backup cron and systemd timers
description: SSH to pve.root searched crontab, /etc/cron.d, and systemd timers
resource: agentmemory://observation/obs_mtoiotr8_cf46a5288aef
tags: ["Proxmox cron jobs", "sanoid syncoid vzdump", "systemd timers", "commandrun"]
timestamp: 2026-09-05T15:07:57.466475+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

SSH inspection of the Proxmox host (pve.root) found no hermes-related cron entries or systemd timers. Existing backup tooling includes sanoid, syncoid-jobs, and vzdump cron jobs, but no backup-check or backup-system schedule is configured.

## Facts
- Root crontab has no entries matching backup or hermes
- /etc/cron.d contains: certbot, cloudflare-ddns, cloudflare-ddns-simple, e2scrub_all, mdadm, php, pihole, repository-maintenance, sanoid, syncoid-jobs, sysstat, vzdump, zfsutils-linux
- No matches for backup-check, backup.system, or backup-system in /etc/cron.d or /etc/crontab
- No systemd timers matching hermes found
- Existing backup-related jobs present: sanoid, syncoid-jobs, vzdump

## Concepts
- Proxmox cron jobs
- sanoid syncoid vzdump
- systemd timers

## Files
- `/etc/cron.d/`

_Importance: 4 · Confidence: 1_
