---
type: CommandRun
title: List Himalaya envelopes
description: Running himalaya envelope list command via terminal
resource: agentmemory://observation/obs_mtp60bel_776ba34e48c3
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "unsolicited response", "commandrun"]
timestamp: 2026-09-06T02:00:44.726697+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_210016
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for a specific date using the himalaya CLI. The command returned several IMAP protocol warnings but successfully reached the table header for the envelope list.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-06
- Output contains IMAP warnings regarding missing text and unsolicited status responses
- HIGHESTMODSEQ is 15404977
- The output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- unsolicited response

_Importance: 2 · Confidence: 1_
