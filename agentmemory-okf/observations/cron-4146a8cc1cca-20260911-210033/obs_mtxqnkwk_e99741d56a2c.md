---
type: CommandRun
title: List Himalaya mail envelopes
description: Running himalaya envelope list for the current date
resource: agentmemory://observation/obs_mtxqnkwk_e99741d56a2c
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "envelope listing", "commandrun"]
timestamp: 2026-09-12T02:00:51.856902+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_210033
importance: 2
confidence: 1
---
# Summary

The user executed a command to list mail envelopes using the himalaya CLI. The command returned several IMAP protocol warnings but successfully prepared the table structure for displaying mail metadata.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-12
- Output contains IMAP warnings regarding missing text and unsolicited HIGHESTMODSEQ responses
- The command output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- envelope listing

_Importance: 2 · Confidence: 1_
