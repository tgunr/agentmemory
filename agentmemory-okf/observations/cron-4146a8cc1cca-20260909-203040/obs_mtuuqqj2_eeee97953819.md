---
type: CommandRun
title: List Himalaya envelopes
description: Retrieving recent email messages via CLI
resource: agentmemory://observation/obs_mtuuqqj2_eeee97953819
tags: ["IMAP protocol", "CLI email client", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-10T01:31:59.042015+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_203040
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list the 15 most recent email envelopes using the Himalaya CLI. The output shows several technical warnings from the imap_client and a list of recent subjects, including system alerts.

## Facts
- Command used: himalaya envelope list --account default -s 15
- IMAP warnings detected regarding missing text and unsolicited HIGHESTMODSEQ status
- Recent emails include notifications from Netdata Cloud, Dave Carlton, and Ground News
- Email ID 112150 reports a failed E2E Install & Update run

## Concepts
- IMAP protocol
- CLI email client
- email envelope
- himalaya

_Importance: 2 · Confidence: 1_
