---
type: CommandRun
title: Listed INBOX emails via himalaya envelope list
description: Ran himalaya to list page 2 of INBOX with 25 messages
resource: agentmemory://observation/obs_mxvpgblo_3b7b5abf84a1
tags: ["himalaya email client", "IMAP envelope listing", "cron notifications", "syncoid-runner", "commandrun"]
timestamp: 2026-12-20T10:30:30.584728+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list emails in the INBOX using the himalaya email client's envelope list subcommand. The command targeted the default account, page 2 with 25 messages, and piped output through head to limit display. The results showed a mix of system cron notifications from a Proxmox server and various marketing/personal emails dated 2026-12-19.

## Facts
- Executed: cd /tmp && /opt/homebrew/bin/himalaya envelope list --account default -m INBOX -s 25 -p 2 -w 200 2&>1 | head -40
- Listed emails from INBOX using the himalaya email client envelope list subcommand
- Targeted the default account, page 2 (-p 2), 25 messages per page (-s 25), width 200 (-w 200)
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Visible email IDs ranged from 369750 down to approximately 369733
- Cron notifications from davec@carltontc.com for syncoid-runner on datasets beta/3cl, alpha/www, rpool/ROOT/pve-1, alpha/developer
- Other senders included Find My, ROCKLER, Kickstarter Pledges, Nail Gun Depot, ACME DOLL, GoDaddy Renewals, Trending on Nextdoor
- Output was truncated by head -40 after approximately 20 table rows

## Concepts
- himalaya email client
- IMAP envelope listing
- cron notifications
- syncoid-runner

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
