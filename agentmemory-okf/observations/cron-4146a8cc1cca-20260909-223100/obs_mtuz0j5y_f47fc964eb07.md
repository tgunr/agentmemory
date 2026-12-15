---
type: CommandRun
title: List Himalaya Envelopes
description: Executing himalaya envelope list for account default
resource: agentmemory://observation/obs_mtuz0j5y_f47fc964eb07
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T03:31:34.531926+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_223100
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for a specific date. The command returned several IMAP protocol warnings regarding missing response fields and untagged status, though the command itself exited successfully.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP warnings detected: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15420971
- The output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE, but no data rows were shown in the tail

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
