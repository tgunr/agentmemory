---
type: CommandRun
title: himalaya CLI lists email envelopes including cron syncoid alerts
description: Ran /opt/homebrew/bin/himalaya envelope list on macOS; task cron:4146a8cc1cca
resource: agentmemory://observation/obs_mxykblyu_ee8dc9cca4be
tags: ["himalaya email CLI", "cron job monitoring", "syncoid sanoid ZFS replication", "Proxmox VE email alerts", "commandrun"]
timestamp: 2026-12-22T10:30:11.190834+00:00
source: agentmemory
session_id: local-b7aa973d1ad280a653e188f12a0715ebc1b9f2d7e063215b2ec507c6a3c381b7
importance: 5
confidence: 1
---
# Summary

A terminal command queried the himalaya email client version and listed the first 15 envelopes from the default account. The output reveals email-based monitoring of ZFS replication via syncoid-runner cron jobs on a Proxmox VE host, alongside personal and security emails. This confirms himalaya is being used to observe infrastructure cron alerts.

## Facts
- himalaya v2.1.0 installed via Homebrew on macOS aarch64, built with smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir support
- Command: /opt/homebrew/bin/himalaya --version; envelope list --account default --page-size 15 | head -40
- Inbox contains order confirmations (TikTok Shop), cron job emails from root@pve running /usr/local/bin/syncoid-runner --cleanup on ZFS datasets (beta/ai, alpha/data, alpha/sources, rpool/ROOT/pve-1, alpha/work)
- Other messages: Chase security alert, Public Surplus auctions, Readwise Books welcome, Sanoid/Syncoid warnings and critical issues, Harbor Freight deals
- Tool call succeeded (status ok, 1834 ms duration), task_id cron:4146a8cc1cca:2afffa70354f4881b758027962300d01

## Concepts
- himalaya email CLI
- cron job monitoring
- syncoid sanoid ZFS replication
- Proxmox VE email alerts

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
