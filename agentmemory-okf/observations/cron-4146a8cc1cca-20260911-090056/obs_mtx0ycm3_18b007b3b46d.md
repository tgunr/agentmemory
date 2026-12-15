---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email account for envelopes on 2026-09-11
resource: agentmemory://observation/obs_mtx0ycm3_18b007b3b46d
tags: ["IMAP protocol", "email envelopes", "himalaya cli", "imap_codec", "commandrun"]
timestamp: 2026-09-11T14:01:24.304663+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_090056
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the default account on a specific date. While the command executed successfully, it yielded IMAP protocol warnings and no actual email entries were displayed in the table.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- Command returned warnings regarding imap_codec and missing UNSEEN responses
- HIGHESTMODSEQ is 15428292
- Output contains an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- email envelopes
- himalaya cli
- imap_codec

_Importance: 3 · Confidence: 1_
