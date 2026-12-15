---
type: CommandRun
title: Failed Himalaya email envelope listing
description: Attempting to list INBOX emails via terminal command
resource: agentmemory://observation/obs_mts6azls_f9a0294f2847
tags: ["CLI argument parsing", "Email search query DSL", "himalaya email client", "commandrun"]
timestamp: 2026-09-08T04:32:21.180429+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_233056
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes using himalaya failed because the command-line arguments were misinterpreted as a malformed search query. The tool expects a specific query DSL rather than standard CLI flags for filtering.

## Facts
- Command: himalaya envelope list --account default --all --mailbox "INBOX" --date 2026-09-08
- Error: Parser failed to recognize --all and --mailbox as valid query arguments
- Himalaya expects specific search terms like 'date', 'before', 'after', 'from', 'to', 'subject', 'body', or 'flag' within the query string

## Concepts
- CLI argument parsing
- Email search query DSL
- himalaya email client

_Importance: 3 · Confidence: 1_
