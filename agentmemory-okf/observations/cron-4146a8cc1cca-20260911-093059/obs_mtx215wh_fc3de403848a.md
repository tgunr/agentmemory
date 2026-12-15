---
type: CommandRun
title: List Himalaya envelopes
description: Running imap list command for current date
resource: agentmemory://observation/obs_mtx215wh_fc3de403848a
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "envelope list", "commandrun"]
timestamp: 2026-09-11T14:31:35.191275+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_093059
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the himalaya CLI for a specific date. The output shows IMAP protocol warnings but provides the table structure for the envelope list.

## Facts
- Command used: himalaya envelope list --account default -- date 2026-09-11
- IMAP warnings detected regarding missing text and unsolicited HIGHESTMODSEQ responses
- The command output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- envelope list

_Importance: 2 · Confidence: 1_
