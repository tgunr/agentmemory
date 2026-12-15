---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtt2dxz8_b44a0f990a01
tags: ["IMAP protocol", "CLI email client", "JSON output", "himalaya", "commandrun"]
timestamp: 2026-09-08T19:30:26.753278+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_143003
importance: 2
confidence: 1
---
# Summary

The user listed the recent email envelopes using the himalaya CLI tool. The output provides a JSON array of email metadata including IDs, flags, subjects, senders, and dates, while also showing some IMAP protocol warnings in the stderr/stdout stream.

## Facts
- Command executed: himalaya envelope list --account default -o json
- Returned 10 email envelopes in JSON format
- IMAP client warnings detected regarding missing text and unsolicited HIGHESTMODSEQ responses
- Envelopes include subjects related to Maker Forums, Kimi API, Gemini, Anker, and GitHub notifications

## Concepts
- IMAP protocol
- CLI email client
- JSON output
- himalaya

## Files
- `N/A`

_Importance: 2 · Confidence: 1_
