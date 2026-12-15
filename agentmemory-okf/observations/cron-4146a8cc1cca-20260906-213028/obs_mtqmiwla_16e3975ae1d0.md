---
type: CommandRun
title: List email envelopes via himalaya
description: Querying IMAP email envelopes for 2026-09-06
resource: agentmemory://observation/obs_mtqmiwla_16e3975ae1d0
tags: ["IMAP", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-07T02:30:52.025739+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_213028
importance: 3
confidence: 1
---
# Summary

The user executed the himalaya CLI to list email envelopes for a specific date. This was likely done to check for recent notifications or error reports in the inbox.

## Facts
- The 'himalaya' CLI tool is located at /opt/homebrew/bin/himalaya
- Command used: himalaya envelope list --account default date 2026-09-06
- IMAP warnings were present regarding missing text and unsolicited status responses (HIGHESTMODSEQ)
- Retrieved 10 email envelopes from the specified date
- Relevant email subject found: "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"

## Concepts
- IMAP
- CLI email client
- himalaya

_Importance: 3 · Confidence: 1_
