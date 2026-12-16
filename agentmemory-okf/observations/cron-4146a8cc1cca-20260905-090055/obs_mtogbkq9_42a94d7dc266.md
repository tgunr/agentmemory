---
type: CommandRun
title: List Himalaya email envelopes
description: Retrieving recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mtogbkq9_42a94d7dc266
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "commandrun"]
timestamp: 2026-09-05T14:01:40.011810+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_090055
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date using the himalaya CLI. The output provided a list of recent emails and some IMAP protocol warnings during the retrieval process.

## Facts
- Command used: himalaya envelope list --account default date $(date -u +%F)
- Found 3 recent emails: ID 112053 (Transaction summary), ID 112049 (Licensing Request), ID 112045 (Atlassian invoice)
- IMAP warnings observed regarding missing text in responses and unsolicited HIGHESTMODSEQ status

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope

## Files
- `/Users/davec`

_Importance: 2 · Confidence: 1_
