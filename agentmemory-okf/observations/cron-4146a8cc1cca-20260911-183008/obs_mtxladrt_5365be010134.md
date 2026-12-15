---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent email activity via terminal
resource: agentmemory://observation/obs_mtxladrt_5365be010134
tags: ["email client", "IMAP protocol", "system monitoring alerts", "E2E testing failure", "commandrun"]
timestamp: 2026-09-11T23:30:37.997978+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_183008
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes using the Himalaya client. The output reveals a failed E2E run notification for hermes-agent and system memory warnings from Netdata.

## Facts
- Command used: himalaya envelope list --account default
- Recent email ID 112189: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)
- Recent email ID 112188: Netdata Cloud alert regarding system memory utilization (79.6%)
- IMAP warnings observed: imap_codec missing text and unsolicited HIGHESTMODSEQ status

## Concepts
- email client
- IMAP protocol
- system monitoring alerts
- E2E testing failure

_Importance: 2 · Confidence: 1_
