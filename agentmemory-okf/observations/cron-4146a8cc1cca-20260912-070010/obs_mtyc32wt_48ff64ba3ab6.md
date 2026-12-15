---
type: CommandRun
title: List email envelopes via Himalaya
description: Retrieving recent email messages using himalaya CLI
resource: agentmemory://observation/obs_mtyc32wt_48ff64ba3ab6
tags: ["IMAP protocol", "CLI email client", "system monitoring alerts", "himalaya", "commandrun"]
timestamp: 2026-09-12T12:00:46.969151+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_070010
importance: 4
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes in JSON format. The output contains technical warnings from the IMAP client and a list of recent emails, including important system alerts from GitHub and Netdata Cloud.

## Facts
- Command used: himalaya envelope list --account default -o json "after 2026-09-11"
- Received several IMAP warnings regarding missing 'text' in responses and unsolicited HIGHESTMODSEQ status.
- Identified critical emails: GitHub E2E run failure and Netdata Cloud alerts regarding web log status on 'pve'.
- Netdata alerts show a transition from 'Critical' (1.1% success) to 'Recovered' (0% successful/100% bad requests).

## Concepts
- IMAP protocol
- CLI email client
- system monitoring alerts
- himalaya

_Importance: 4 · Confidence: 1_
