---
type: CommandRun
title: List email envelopes via himalaya
description: Retrieving recent emails using the himalaya CLI
resource: agentmemory://observation/obs_mtxdsq5g_b47d8aabe70a
tags: ["IMAP protocol", "email envelope", "system monitoring alerts", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T20:00:56.923394+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_150036
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the default account. The output shows recent system monitoring alerts and several IMAP protocol warnings related to untagged responses and missing text fields.

## Facts
- Command used: himalaya envelope list --account default
- Recent emails include alerts from Netdata Cloud regarding system memory utilization on pve
- IMAP warnings detected: missing text in response and missing UNSEEN OK untagged response
- HIGHESTMODSEQ identified as 15431878

## Concepts
- IMAP protocol
- email envelope
- system monitoring alerts
- himalaya CLI

_Importance: 2 · Confidence: 1_
