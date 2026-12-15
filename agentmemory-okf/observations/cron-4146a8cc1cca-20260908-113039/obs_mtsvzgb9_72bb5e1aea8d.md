---
type: CommandRun
title: List Himalaya email envelopes
description: Checking email message list via himalaya CLI
resource: agentmemory://observation/obs_mtsvzgb9_72bb5e1aea8d
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "email envelope", "commandrun"]
timestamp: 2026-09-08T16:31:12.974032+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_113039
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the default account. The output showed several IMAP codec and client warnings but successfully prepared the table structure for the message list.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-08
- IMAP warnings detected regarding missing text in response and unsolicited HIGHESTMODSEQ status
- The command returned a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- email envelope

_Importance: 2 · Confidence: 1_
