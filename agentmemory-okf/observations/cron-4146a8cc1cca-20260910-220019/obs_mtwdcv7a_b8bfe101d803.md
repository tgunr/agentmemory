---
type: CommandRun
title: List email envelopes via Himalaya
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtwdcv7a_b8bfe101d803
tags: ["IMAP protocol", "CLI email client", "Himalaya", "commandrun"]
timestamp: 2026-09-11T03:00:50.800450+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_220019
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list recent email envelopes using the Himalaya CLI. The output shows several recent emails and some IMAP protocol warnings from the underlying imap_client.

## Facts
- Command used: himalaya envelope list --account default
- IMAP client warnings present regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- Recent emails include discussions on factor/factor PR #3210 and hermes-agent E2E failures

## Concepts
- IMAP protocol
- CLI email client
- Himalaya

_Importance: 2 · Confidence: 1_
