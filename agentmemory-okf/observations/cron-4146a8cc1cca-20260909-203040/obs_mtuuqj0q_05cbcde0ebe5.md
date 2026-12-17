---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying mail envelopes for 2026-09-10 using himalaya CLI
resource: agentmemory://observation/obs_mtuuqj0q_05cbcde0ebe5
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T01:31:49.309315+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_203040
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes for a specific date using the himalaya CLI. While the command executed successfully, the output contains IMAP protocol warnings and an empty table, suggesting no envelopes matched the criteria or there are minor protocol synchronization issues.

## Facts
- Command executed: himalaya envelope list --account default -s 100 date 2026-09-10
- IMAP warnings detected regarding missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15420971
- The command output shows an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
