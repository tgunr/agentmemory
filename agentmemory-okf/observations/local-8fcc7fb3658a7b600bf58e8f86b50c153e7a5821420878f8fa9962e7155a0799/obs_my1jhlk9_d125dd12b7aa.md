---
type: CommandRun
title: Himalaya email client lists 25 recent messages
description: Terminal command executed via himalaya envelope list
resource: agentmemory://observation/obs_my1jhlk9_d125dd12b7aa
tags: ["Himalaya email client", "terminal email client", "cron job monitoring", "ZFS syncoid replication", "email envelope listing", "commandrun"]
timestamp: 2026-12-24T12:30:09.513854+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 4
confidence: 1
---
# Summary

A terminal command ran the Himalaya email client to list the 25 most recent email envelopes from the default account. The output shows a mix of personal emails, newsletters, and automated cron job notifications from a Proxmox VE server running ZFS syncoid replication tasks. The command executed successfully in 1181ms, revealing infrastructure details including dataset names and monitoring emails from root and davec@carltontc.com.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 25 2&&1
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- 25 most recent emails displayed, IDs ranging from 370137 to 370120
- Notable senders include Houston Chronicle, Readwise, Navigraph, USAA, ACME DOLL, and cron/syncoid notifications from davec@carltontc.com
- Syncoid cron jobs reference ZFS datasets: alpha/sources, alpha/data, beta/ai, rpool/ROOT/pve-1, alpha/work, dpool
- Command completed successfully in 1181ms with no errors
- Task ID: cron:4146a8cc1cca:9d089db1c53e458fa903b84404e38124

## Concepts
- Himalaya email client
- terminal email client
- cron job monitoring
- ZFS syncoid replication
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
