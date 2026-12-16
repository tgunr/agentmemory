---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list command via terminal
resource: agentmemory://observation/obs_mtwfigkz_04e4af576d41
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-11T04:01:11.021482+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_230028
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. While the command returned a table header, several IMAP protocol warnings were logged during the fetch process.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- IMAP warnings detected: imap_codec::response regarding missing text and imap_client::tasks::resolver regarding unsolicited HIGHESTMODSEQ
- The output provides a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_codec

_Importance: 3 · Confidence: 1_
