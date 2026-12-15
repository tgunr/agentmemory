---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email account for envelopes on 2026-09-12
resource: agentmemory://observation/obs_mtxpoyyx_73233f006021
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-12T01:33:57.119912+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_203028
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for a specific date using the Himalaya CLI. The command returned several IMAP codec and client warnings, but successfully produced the expected table structure for email metadata.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-12
- Output includes IMAP protocol warnings regarding missing text and unsolicited status responses
- HIGHESTMODSEQ value detected is 15432163
- The command successfully returned an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

_Importance: 2 · Confidence: 1_
