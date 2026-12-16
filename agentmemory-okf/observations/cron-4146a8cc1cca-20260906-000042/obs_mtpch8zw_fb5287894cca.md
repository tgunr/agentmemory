---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying IMAP envelopes for 2026-09-05
resource: agentmemory://observation/obs_mtpch8zw_fb5287894cca
tags: ["IMAP protocol", "CLI email client", "JSON output", "email envelope", "commandrun"]
timestamp: 2026-09-06T05:01:52.453582+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_000042
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to retrieve a JSON list of email envelopes for a specific date. The output contains both IMAP protocol warnings and the requested email metadata (ID, subject, sender, recipient, and date).

## Facts
- Command used: himalaya -o json envelope list --account default date 2026-09-05
- Retrieved 10 email envelopes
- Notable subjects include "New off-peak rates: 50% lower prices for DeepSeek-V4" and "[tgunr/hermes-agent] Run failed: Install & Update E2E"
- IMAP warnings observed regarding missing text and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP protocol
- CLI email client
- JSON output
- email envelope

## Files
- `None`

_Importance: 3 · Confidence: 1_
