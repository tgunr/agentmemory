---
type: CommandRun
title: List email envelopes via himalaya
description: Using himalaya CLI to fetch recent email metadata
resource: agentmemory://observation/obs_mtte85m2_097c3938bf6c
tags: ["IMAP protocol", "CLI email client", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-09T01:01:52.101187+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_200052
importance: 3
confidence: 1
---
# Summary

The user queried the himalaya CLI to list email envelopes received since 2026-09-01. The output shows a list of recent subjects, senders, and timestamps, alongside several IMAP protocol warnings.

## Facts
- Command executed: himalaya envelope list --account default
- Identified several recent emails, including one regarding [tgunr/hermes-agent] run failures
- IMAP client warnings present regarding missing UNSEEN OK untagged responses and HIGHESTMODSEQ
- Recent email IDs range from 112108 to 112127

## Concepts
- IMAP protocol
- CLI email client
- email envelope
- himalaya

## Files
- `.github/workflows/install-e2e.yml`

_Importance: 3 · Confidence: 1_
