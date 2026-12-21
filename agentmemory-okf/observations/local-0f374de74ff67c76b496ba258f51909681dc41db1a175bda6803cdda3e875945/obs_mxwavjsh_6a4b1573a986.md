---
type: CommandRun
title: Himalaya envelope list for gmail account
description: Listed 15 most recent emails via himalaya CLI
resource: agentmemory://observation/obs_mxwavjsh_6a4b1573a986
tags: ["himalaya CLI", "email envelope list", "gmail account access", "commandrun"]
timestamp: 2026-12-20T20:30:12.977393+00:00
source: agentmemory
session_id: local-0f374de74ff67c76b496ba258f51909681dc41db1a175bda6803cdda3e875945
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya CLI to list envelopes for the gmail account with a page size of 15. The command succeeded, returning a table of recent emails including threads about Hermes Agent, receipts, and various digests. This shows email access and listing functionality working via terminal.

## Facts
- Executed command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2>&1 | tail -40
- Command completed successfully in 811ms with status ok
- Tool call ID: call_631e81d4e1f3f398d5b00493
- Task ID: cron:4146a8cc1cca:f647c211c6674ff98ea630cc0214045f
- Output displayed email table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Most recent email ID 114810: "Re: Hermes Agent" from davec@mac.com at 2026-12-20 13:31-06:00, 8.84 KiB
- Other emails include receipts from Kilo Code, Nextdoor, History, Quora, Microsoft Rewards, VoIP.ms

## Concepts
- himalaya CLI
- email envelope list
- gmail account access

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
