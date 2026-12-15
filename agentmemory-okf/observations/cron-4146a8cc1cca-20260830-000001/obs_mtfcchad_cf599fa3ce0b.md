---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mtfcchad_cf599fa3ce0b
tags: ["IMAP protocol", "CLI email client", "himalaya", "email envelope", "commandrun"]
timestamp: 2026-08-30T05:00:28.160961+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_000001
importance: 3
confidence: 1
---
# Summary

The user ran a loop to list email envelopes for the last two days using the himalaya CLI. The output shows a list of recent emails and several IMAP protocol warnings during the fetch process.

## Facts
- Command executed: himalaya envelope list for dates 2026-08-29 and 2026-08-30
- Found several emails including run failure notifications from [tgunr/hermes-agent]
- IMAP client warnings observed regarding missing text and UNSEEN OK untagged responses
- Relevant email IDs: 111930, 111929, 111928, 111927, 111926, 111925, 111924, 111923, 111922, 111921

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- email envelope

_Importance: 3 · Confidence: 1_
