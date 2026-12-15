---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mtv3abu4_3b332a7202f7
tags: ["IMAP", "CLI email client", "himalaya", "email envelopes", "commandrun"]
timestamp: 2026-09-10T05:31:10.049741+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_003020
importance: 3
confidence: 1
---
# Summary

The user listed recent email envelopes using the himalaya CLI. The output includes a critical failure notification from hermes-agent which may be relevant to current debugging tasks.

## Facts
- Command executed: himalaya envelope list --account default
- Output shows several recent emails including a notification regarding "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"
- IMAP client warnings detected regarding missing text and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP
- CLI email client
- himalaya
- email envelopes

_Importance: 3 · Confidence: 1_
