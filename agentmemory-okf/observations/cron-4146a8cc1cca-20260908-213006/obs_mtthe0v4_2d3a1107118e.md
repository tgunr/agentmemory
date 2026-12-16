---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtthe0v4_2d3a1107118e
tags: ["IMAP protocol", "email client", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-09T02:30:24.728941+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_213006
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the Himalaya CLI. The command returned several IMAP codec and client warnings, though the command itself exited successfully with an empty list table.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09
- IMAP client warnings detected regarding missing text and unsolicited HIGHESTMODSEQ responses
- IMAP client reported a missing required UNSEEN OK untagged response
- The command output includes an empty email list table header

## Concepts
- IMAP protocol
- email client
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
