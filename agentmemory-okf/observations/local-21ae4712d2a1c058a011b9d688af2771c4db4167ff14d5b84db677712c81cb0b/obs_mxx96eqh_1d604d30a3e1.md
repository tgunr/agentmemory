---
type: CommandRun
title: himalaya envelope list executed for default INBOX page 2
description: Terminal command listing email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxx96eqh_1d604d30a3e1
tags: ["himalaya email CLI", "IMAP envelope listing", "cron job email notifications", "commandrun"]
timestamp: 2026-12-21T12:30:26.585429+00:00
source: agentmemory
session_id: local-21ae4712d2a1c058a011b9d688af2771c4db4167ff14d5b84db677712c81cb0b
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list email envelope headers for the default account's INBOX, page 2 with 20 items per page. The command completed successfully in 1.2 seconds, returning a table of recent emails including marketing, cron job notifications, and delivery/shipping messages dated 2026-12-20 to 2026-12-21.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope list --account default --mailbox INBOX --page 2 --page-size 20
- Status: ok, no error, duration 1204 ms; task_id cron:4146a8cc1cca:1ff6a0246cb3403694adf74942903a9a; tool_call_id call_58e221280341323521183149
- Output shows page 2 envelopes with IDs 369825 down to 369811; columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Senders include Harbor Freight, Green Tractor Talk, davec@carltontc.com (syncoid-runner cron jobs), FedEx Delivery Manager, PwnCNC, IMDb, ROCKLER, USAA, Kickstarter Pledges
- Message dates range from 2026-12-20 to 2026-12-21

## Concepts
- himalaya email CLI
- IMAP envelope listing
- cron job email notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
