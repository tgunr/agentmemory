---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent email notifications via himalaya CLI
resource: agentmemory://observation/obs_mtyfasnn_ca7471be1374
tags: ["IMAP protocol", "email envelope", "system monitoring alerts", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T13:30:45.767794+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_083019
importance: 2
confidence: 1
---
# Summary

The user listed recent email envelopes using the himalaya CLI to check for system alerts. The output shows several Netdata Cloud monitoring alerts and a CI failure notification, alongside some IMAP protocol warnings.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-12
- IMAP warnings observed: missing 'text' in codec and missing UNSEEN OK untagged response
- Recent email subjects include E2E test failures and Netdata Cloud alerts
- Netdata alerts indicate web log status changes (Critical/Warning/Recovered) on 'pve'

## Concepts
- IMAP protocol
- email envelope
- system monitoring alerts
- himalaya CLI

_Importance: 2 · Confidence: 1_
