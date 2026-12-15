---
type: CommandRun
title: List Himalaya email envelopes
description: Querying IMAP account via himalaya CLI
resource: agentmemory://observation/obs_mtwb7jsn_8a54fdbe5982
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-11T02:00:43.507817+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_210010
importance: 2
confidence: 1
---
# Summary

The user listed the most recent email envelopes using the Himalaya CLI. The output shows several unread emails and some IMAP protocol warnings during the connection process.

## Facts
- Command executed: himalaya envelope list --account default
- IMAP warnings observed regarding missing text in imap_codec and unsolicited HIGHESTMODSEQ responses
- List contains multiple emails including subjects about 'ChatGPT (Codex) Desktop support' and '[tgunr/hermes-agent] Run failed'
- Email ID 112167 relates to an E2E installation failure

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_codec

## Files
- `N/A`

_Importance: 2 · Confidence: 1_
