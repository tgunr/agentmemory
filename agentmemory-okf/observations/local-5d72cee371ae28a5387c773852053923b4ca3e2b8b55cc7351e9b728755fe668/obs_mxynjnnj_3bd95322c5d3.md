---
type: CommandRun
title: himalaya envelope list retrieves 40 email headers
description: Terminal command listing email envelopes from default account
resource: agentmemory://observation/obs_mxynjnnj_3bd95322c5d3
tags: ["himalaya CLI email client", "cron job monitoring", "Proxmox VE syncoid backups", "ZFS dataset replication", "commandrun"]
timestamp: 2026-12-22T12:00:25.471685+00:00
source: agentmemory
session_id: local-5d72cee371ae28a5387c773852053923b4ca3e2b8b55cc7351e9b728755fe668
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes from the default mail account, returning JSON output limited to 20000 bytes. The command completed successfully in 4169ms. The output reveals personal emails (USAA, TikTok Shop) and automated cron backup notifications from a Proxmox VE server running syncoid-runner on several ZFS datasets, all marked as seen.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 --json
- Tool: terminal, duration: 4169ms, status: ok, no error
- Output truncated at 20000 bytes via head -c
- Emails include USAA deposit notification, TikTok Shop order confirmation, and multiple Proxmox VE cron backup notifications
- Cron subjects reference syncoid-runner --cleanup for datasets: beta/ai, alpha/data, alpha/sources, rpool/ROOT/pve-1, alpha/work
- All retrieved envelopes have the \\Seen flag set
- Recipient address across messages: davec@mac.com and root@pve.polymicro.net

## Concepts
- himalaya CLI email client
- cron job monitoring
- Proxmox VE syncoid backups
- ZFS dataset replication

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
