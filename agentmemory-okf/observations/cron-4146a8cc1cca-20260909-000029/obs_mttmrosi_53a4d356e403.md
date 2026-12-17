---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list via terminal
resource: agentmemory://observation/obs_mttmrosi_53a4d356e403
tags: ["IMAP protocol", "email envelope", "CLI", "untagged response", "commandrun"]
timestamp: 2026-09-09T05:01:00.347883+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_000029
importance: 2
confidence: 1
---
# Summary

The user listed the email envelopes using the Himalaya CLI. The command revealed several recent emails and some IMAP protocol warnings (imap_codec and imap_client) related to untagged responses and missing text fields.

## Facts
- Command executed: himalaya envelope list --account default
- Output contains IMAP warnings regarding missing text and untagged responses
- The list includes recent emails with IDs ranging from 112119 to 112129
- IMAP HIGHESTMODSEQ is 15416530

## Concepts
- IMAP protocol
- email envelope
- CLI
- untagged response

_Importance: 2 · Confidence: 1_
