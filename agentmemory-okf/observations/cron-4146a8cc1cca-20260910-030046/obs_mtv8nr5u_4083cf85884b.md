---
type: CommandRun
title: List email envelopes via Himalaya
description: Running himalaya envelope list for 2026-09-09
resource: agentmemory://observation/obs_mtv8nr5u_4083cf85884b
tags: ["IMAP protocol", "CLI email client", "email envelope", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T08:01:34.522920+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_030046
importance: 3
confidence: 1
---
# Summary

The user queried the Himalaya CLI to list email envelopes for the previous day. The output shows several IMAP protocol warnings but successfully lists recent emails, including one regarding a failed E2E run for hermes-agent.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-09
- IMAP warnings detected regarding missing text rectification and untagged HIGHESTMODSEQ responses
- Retrieved 10 email envelopes from 2026-09-09
- One relevant email: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981) from Dave Carlton

## Concepts
- IMAP protocol
- CLI email client
- email envelope
- himalaya CLI

_Importance: 3 · Confidence: 1_
