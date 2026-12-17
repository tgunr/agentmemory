---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya command to inspect mailbox contents
resource: agentmemory://observation/obs_mxquwdw1_b9c4a4ad57ea
tags: ["email client", "himalaya", "syncoid-runner", "cron jobs", "zfs replication", "commandrun"]
timestamp: 2026-12-17T01:04:07.249212+00:00
source: agentmemory
session_id: local-80f5e549463eba21537f458c1edfba811541fbd5a00a40b1384b13600810b7fd
importance: 3
confidence: 1
---
# Summary

The user ran a command to list the contents of the default Himalaya email account. The output shows a list of recent emails, including several status reports from syncoid-runner cron jobs on a Proxmox (pve) host.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25
- The mailbox contains multiple automated system notifications, specifically cron job outputs from syncoid-runner.
- Syncoid-runner tasks include cleanup for datasets: beta/zips, alpha/documentation, rpool/ROOT/pve-1, alpha/www, beta/3cl, alpha/repository.

## Concepts
- email client
- himalaya
- syncoid-runner
- cron jobs
- zfs replication

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 3 · Confidence: 1_
