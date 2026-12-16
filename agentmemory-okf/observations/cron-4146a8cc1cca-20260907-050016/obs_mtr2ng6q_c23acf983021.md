---
type: CommandRun
title: List Himalaya email envelopes
description: Querying mail envelopes for the current date
resource: agentmemory://observation/obs_mtr2ng6q_c23acf983021
tags: ["IMAP", "email envelope", "CLI", "himalaya", "commandrun"]
timestamp: 2026-09-07T10:02:17.886179+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_050016
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the current date. The command executed successfully but returned no email entries, showing only the table header.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-07
- The command returned an empty table for the specified date
- IMAP warnings were observed regarding missing text in response and untagged status (HIGHESTMODSEQ 15409128)

## Concepts
- IMAP
- email envelope
- CLI
- himalaya

_Importance: 2 · Confidence: 1_
