---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent email messages via CLI
resource: agentmemory://observation/obs_mts0w80y_08f08a866ad9
tags: ["IMAP protocol", "CLI email client", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-08T02:00:54.165788+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_210032
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the Himalaya CLI. The output shows several recent emails, including technical alerts and news digests, while noting some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default
- IMAP warnings present regarding missing text and unsolicited HIGHESTMODSEQ responses
- Total list contains various subjects including CI failure notifications ([tgunr/hermes-agent], [tgunr/warp])
- Email IDs range from 112091 to 112109 in the visible snippet

## Concepts
- IMAP protocol
- CLI email client
- email envelope
- himalaya

_Importance: 2 · Confidence: 1_
