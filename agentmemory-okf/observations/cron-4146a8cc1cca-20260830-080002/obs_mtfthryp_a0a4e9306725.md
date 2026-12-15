---
type: CommandRun
title: List email envelopes via Himalaya
description: Using himalaya CLI to inspect IMAP messages
resource: agentmemory://observation/obs_mtfthryp_a0a4e9306725
tags: ["IMAP protocol", "MODSEQ", "himalaya CLI", "email envelope", "commandrun"]
timestamp: 2026-08-30T13:00:28.751692+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_080002
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date using the Himalaya CLI. The output shows several IMAP protocol warnings and a list of recent emails, including a critical failure notification from the hermes-agent.

## Facts
- Command used: himalaya envelope list --account default date 2026-08-30
- IMAP client warnings encountered regarding missing text in responses and missing UNSEEN OK untagged responses
- Highest MODSEQ identified as 15375592
- Email ID 111934 contains a failure notification: "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"

## Concepts
- IMAP protocol
- MODSEQ
- himalaya CLI
- email envelope

_Importance: 3 · Confidence: 1_
