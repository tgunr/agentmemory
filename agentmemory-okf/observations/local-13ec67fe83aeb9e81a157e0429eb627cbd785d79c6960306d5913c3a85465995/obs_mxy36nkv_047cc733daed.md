---
type: CommandRun
title: himalaya inbox triage read two email accounts
description: Terminal command read gmail msg 114875 and default/iCloud msg 369860 via himalaya IMAP
resource: agentmemory://observation/obs_mxy36nkv_047cc733daed
tags: ["himalaya", "IMAP email", "inbox triage", "cron", "Google Cloud billing", "Sanoid/Syncoid", "ZFS replication", "Snyk account deletion", "commandrun"]
timestamp: 2026-12-22T02:30:26.527641+00:00
source: agentmemory
session_id: local-13ec67fe83aeb9e81a157e0429eb627cbd785d79c6960306d5913c3a85465995
importance: 5
confidence: 1
---
# Summary

A terminal command used himalaya to read email from two IMAP accounts as part of an automated inbox triage cron job. The output surfaced actionable items: a past-due Google Cloud billing account threatening project suspension, a week-long Sanoid/Syncoid ZFS replication failure on pve, an inactive Snyk free account queued for deletion, and a low VoIP.ms balance. No human replies were drafted.

## Facts
- Command: himalaya message read --account gmail 114875 and --account default 369860, run in /tmp with 180s timeout
- Inbox triage run of Mon 2026-12-21 19:30 CST, window since 2026-12-20 (~36h), both accounts fetched successfully with no pagination gaps
- Accounts: default = iCloud davec@mac.com, gmail = davec@carltontc.com
- Google Cloud billing past due: billing account 0195AE-0A2C7D-ECD4BC, project just-vent-403414 at risk of suspension
- Sanoid/Syncoid CRITICAL on pve: 6th consecutive day of same alert (Dec 16-21), backups failing silently for a week, destination datasets inaccessible
- Snyk free account "tgunr" inactive 60+ days, queued for deletion 30 days after queueing
- VoIP.ms balance $9.21, below $10 threshold
- Read-only run, no send/draft/archive actions taken

## Concepts
- himalaya
- IMAP email
- inbox triage
- cron
- Google Cloud billing
- Sanoid/Syncoid
- ZFS replication
- Snyk account deletion

_Importance: 5 · Confidence: 1_
