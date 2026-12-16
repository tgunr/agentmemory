---
type: CommandRun
title: List Himalaya email envelopes
description: Retrieving recent email messages using himalaya CLI
resource: agentmemory://observation/obs_mttd4yt4_6b909f17cb98
tags: ["IMAP protocol", "CLI email client", "himalaya", "email envelope", "commandrun"]
timestamp: 2026-09-09T00:31:23.701881+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_193047
importance: 2
confidence: 1
---
# Summary

The user ran a command to list email envelopes from the default account for the previous day. The output shows recent email metadata and some IMAP protocol warnings during the retrieval process.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-08
- The output contains IMAP warnings regarding missing text rectification and untagged responses (HIGHESTMODSEQ).
- Total of 10 recent emails listed ranging from ID 112112 to 112127.
- Includes subjects related to Geopolitics, News, GitHub workflow failures, and AI updates.

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- email envelope

## Files
- `.github/workflows/install-e2e.yml`

_Importance: 2 · Confidence: 1_
