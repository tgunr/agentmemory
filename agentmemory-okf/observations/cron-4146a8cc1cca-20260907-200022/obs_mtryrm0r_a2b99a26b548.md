---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtryrm0r_a2b99a26b548
tags: ["IMAP protocol", "CLI envelope listing", "himalaya email client", "commandrun"]
timestamp: 2026-09-08T01:01:19.795007+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_200022
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for messages after 2026-09-07. While the command completed successfully with exit code 0, no envelopes were found, and several IMAP protocol warnings were logged during the process.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-07
- The command returned an empty table for the specified date range
- IMAP warnings encountered: missing text in imap_codec, unsolicited HIGHESTMODSEQ response, and missing UNSEEN OK untagged response

## Concepts
- IMAP protocol
- CLI envelope listing
- himalaya email client

_Importance: 3 · Confidence: 1_
