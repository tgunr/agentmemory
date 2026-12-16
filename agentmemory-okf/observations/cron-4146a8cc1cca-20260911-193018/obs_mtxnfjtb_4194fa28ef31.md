---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtxnfjtb_4194fa28ef31
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-12T00:30:38.343627+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_193018
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The output shows several IMAP codec and client warnings, but the command successfully reached the table header output stage.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-12
- Output contains IMAP protocol warnings regarding missing text and unsolicited HIGHESTMODSEQ status
- The command successfully generated a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_codec

_Importance: 2 · Confidence: 1_
