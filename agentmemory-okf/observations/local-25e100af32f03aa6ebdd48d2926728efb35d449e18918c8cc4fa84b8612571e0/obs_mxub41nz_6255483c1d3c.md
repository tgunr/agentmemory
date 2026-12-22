---
type: CommandRun
title: Himalaya email envelope list executed via terminal
description: Listed 30 most recent INBOX emails using himalaya CLI
resource: agentmemory://observation/obs_mxub41nz_6255483c1d3c
tags: ["himalaya CLI", "IMAP email envelope listing", "cron", "syncoid", "ZFS replication", "Proxmox (pve)", "commandrun"]
timestamp: 2026-12-19T11:01:17.039064+00:00
source: agentmemory
session_id: local-25e100af32f03aa6ebdd48d2926728efb35d449e18918c8cc4fa84b8612571e0
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list envelope headers from the default account's INBOX, limited to 30 messages. The command succeeded and returned a truncated table of recent emails, including system cron notifications for syncoid/ZFS replication on a Proxmox host, marketing emails, and an X verification code. This matters because it reveals the email monitoring setup and dataset backup jobs running on the pve host.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope list --account default -m INBOX -s 30 2&>1 | head -60
- Status: ok, duration 1629 ms, no error; task_id cron:4146a8cc1cca:33050fc5da09473fac2e564b8ba27333
- Output is a table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Recent emails include X verification code (ID 369704), syncoid-runner cron jobs for ZFS datasets alpha/data, beta/ai, alpha/sources, alpha/work, rpool/ROOT/pve-1, dpool, beta/zips
- Other senders: Sanoid/Syncoid Monitoring, Harbor Freight, GoDaddy Renewals, Costco Wholesale, TundraSolutions.com, Brian Roemmele Report, St. Jude Children's Research
- Cron emails originate from <root@pve> via davec@carltontc.com

## Concepts
- himalaya CLI
- IMAP email envelope listing
- cron
- syncoid
- ZFS replication
- Proxmox (pve)

## Files
- `/opt/homebrew/bin/himalaya`
- `/usr/local/bin/syncoid-runner`

_Importance: 3 · Confidence: 1_
