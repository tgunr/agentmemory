---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list via terminal
resource: agentmemory://observation/obs_mtyiil5o_e8cc9329cffa
tags: ["IMAP protocol", "email envelope", "himalaya client", "JSON output", "commandrun"]
timestamp: 2026-09-12T15:00:48.140606+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_100031
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya client. The output provides a JSON snapshot of recent messages and highlights some IMAP protocol warnings during the retrieval process.

## Facts
- Command used: himalaya envelope list --account default -o json
- Output includes a JSON list of recent email messages
- IMAP warnings detected: imap_codec::response (missing text) and imap_client::tasks::resolver (unsolicited status)
- Recent emails include security alerts, GitHub notifications, and Netdata Cloud monitoring alerts

## Concepts
- IMAP protocol
- email envelope
- himalaya client
- JSON output

_Importance: 2 · Confidence: 1_
