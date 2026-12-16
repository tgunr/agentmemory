---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list command for the default account
resource: agentmemory://observation/obs_mtwcal7u_ec2444383125
tags: ["IMAP protocol", "CLI email client", "himalaya", "envelope listing", "commandrun"]
timestamp: 2026-09-11T02:31:04.930299+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_213014
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes from the previous day using the Himalaya CLI. While some IMAP protocol warnings were emitted during the process, the command successfully returned a table of recent messages.

## Facts
- Command used: himalaya envelope list --account default "date 2026-09-10 order by date desc"
- IMAP warnings detected regarding missing text in codec responses and unsolicited HIGHESTMODSEQ status
- Successfully retrieved recent email metadata including IDs, flags, subjects, from, and dates
- Recent email subjects include "The Daily Ground Sep 10th", "ChatGPT (Codex) Desktop support", and "[tgunr/hermes-agent] Run failed"

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- envelope listing

## Files
- `none`

_Importance: 3 · Confidence: 1_
