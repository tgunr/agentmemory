---
type: CommandRun
title: himalaya envelope list for gmail and default sent mailboxes
description: Cron task listing sent email envelopes via terminal
resource: agentmemory://observation/obs_mxycvmgs_97daf68943de
tags: ["himalaya email client", "IMAP envelope listing", "cron monitoring", "Sanoid/Syncoid ZFS replication", "commandrun"]
timestamp: 2026-12-22T07:01:48.028522+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 4
confidence: 1
---
# Summary

A terminal command ran himalaya envelope list against two email accounts (gmail and default) to inspect sent mail. The gmail account returned system monitoring and cron job emails from a Proxmox host (pve), including Sanoid/Syncoid alerts and syncoid-runner cleanup reports for various ZFS datasets. The default account output was truncated after its header.

## Facts
- Tool: terminal, duration 2040ms, status ok, no error
- Task ID: cron:4146a8cc1cca:3eb7621715104fc8a9e1326d9027cda6
- Command used /opt/homebrew/bin/himalaya to list envelopes for accounts gmail and default, mailbox sent, page-size 15
- Gmail sent output shows 15 envelopes from root and Cron Daemon, dated 2026-12-21 to 2026-12-22
- Subjects include Sanoid/Syncoid Monitoring warnings/critical issues and syncoid-runner cleanup cron jobs for datasets rpool/ROOT/pve-1, dpool, alpha/*, beta/*
- Default sent section header printed but output truncated in observation

## Concepts
- himalaya email client
- IMAP envelope listing
- cron monitoring
- Sanoid/Syncoid ZFS replication

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
