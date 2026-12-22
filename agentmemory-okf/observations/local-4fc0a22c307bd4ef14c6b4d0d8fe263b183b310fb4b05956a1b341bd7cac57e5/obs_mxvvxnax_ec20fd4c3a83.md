---
type: CommandRun
title: himalaya CLI email triage reveals pve backup warnings
description: Read Gmail message 114797 and scanned for Sanoid/Syncoid warnings across accounts
resource: agentmemory://observation/obs_mxvvxnax_ec20fd4c3a83
tags: ["himalaya email CLI", "inbox triage", "Sanoid/Syncoid monitoring", "pve backup warnings", "syncoid replication", "commandrun"]
timestamp: 2026-12-20T13:31:56.595507+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read a Gmail message and scan for Sanoid/Syncoid warning emails. The output revealed a cronjob inbox triage summary flagging three attention items: an expiring SubQ free trial, a low VoIP.ms balance, and recurring pve backup warnings about unreachable syncoid replication destinations and missing ZFS snapshots. A separate warnings mail from root confirmed the same pve/syncoid issues.

## Facts
- Command ran /opt/homebrew/bin/himalaya message read --account gmail 114797 and scanned default account for Sanoid/Syncoid warnings
- Cronjob response (job_id: 4146a8cc1cca) summarized inbox triage for iCloud davec@mac.com and Gmail davec@carltontc.com, Dec 18–20, read-only
- Item 1: SubQ free trial ends tonight Dec 20 midnight PT; Savant and Snap drop to 50% pay-as-you-go after
- Item 2: VoIP.ms balance low at $9.22 on account 581289, below $10 threshold
- Item 3: pve backup warnings recurring daily; syncoid destinations root@syncoid.polymicro.net:data1/{data,repository,sources} not accessible
- No snapshots found on destination tank/alpha/media, tank/alpha/sites, tank/dpool
- Warnings mail from root@localhost confirmed same pve syncoid accessibility and snapshot issues

## Concepts
- himalaya email CLI
- inbox triage
- Sanoid/Syncoid monitoring
- pve backup warnings
- syncoid replication

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
