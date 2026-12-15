---
type: CommandRun
title: List email envelopes via himalaya
description: Checking for recent email notifications using himalaya CLI
resource: agentmemory://observation/obs_mteyfgm9_b3f4663857cd
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "shell loop", "commandrun"]
timestamp: 2026-08-29T22:30:52.637828+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_173000
importance: 3
confidence: 1
---
# Summary

The user executed a looped shell command to list email envelopes for the current date using the himalaya CLI. While several IMAP codec and task resolver warnings were observed, the tool successfully retrieved a list of recent emails, including relevant build failure notifications.

## Facts
- Command used: himalaya envelope list --account default date 2026-08-29
- The command emitted several IMAP protocol warnings regarding missing text and unsolicited status responses (HIGHESTMODSEQ).
- Emails retrieved include notifications about '[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)'.
- The command was run in a loop to observe changes/stability.

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- shell loop

_Importance: 3 · Confidence: 1_
