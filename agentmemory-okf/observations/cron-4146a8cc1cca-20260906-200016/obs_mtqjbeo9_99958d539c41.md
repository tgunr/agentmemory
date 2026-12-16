---
type: CommandRun
title: List Himalaya Envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtqjbeo9_99958d539c41
tags: ["IMAP protocol", "CLI email client", "imap_codec", "himalaya", "commandrun"]
timestamp: 2026-09-07T01:01:03.361775+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_200016
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the current date using the himalaya CLI. The command returned several IMAP protocol warnings but successfully prepared to display the envelope table.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-07
- IMAP warnings detected: missing text in response, unsolicited HIGHESTMODSEQ, and missing UNSEEN OK untagged response
- The output shows the beginning of a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI email client
- imap_codec
- himalaya

_Importance: 2 · Confidence: 1_
