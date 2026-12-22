---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list for default account, page size 60
resource: agentmemory://observation/obs_mxvtqhpf_cf5351e14767
tags: ["himalaya email client", "envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-20T12:30:23.522006+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 2
confidence: 1
---
# Summary

The user ran the himalaya email CLI to list envelopes for the default account, retrieving the first 60 messages. The output shows a mix of newsletters, cron monitoring alerts, and system emails dated around 2026-12-20, confirming the email client is functional and connected.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 | sed -n '1,70p'
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Message IDs range from 369780 down to at least 369765
- Senders include Medium Daily Digest, Houston Chronicle, Kickstargogo, Internxt, davec@carltontc.com, Harvey Tools, Amazon.com, Wikiloc, root
- Includes cron job emails for syncoid-runner datasets (beta/ai, alpha/sources, rpool/ROOT/pve-1, alpha/work, alpha/data)
- Output truncated after approximately 70 lines

## Concepts
- himalaya email client
- envelope list
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
