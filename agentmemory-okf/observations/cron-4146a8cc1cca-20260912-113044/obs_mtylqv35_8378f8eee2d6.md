---
type: CommandRun
title: List email envelopes via Himalaya
description: Using himalaya CLI to fetch recent email metadata
resource: agentmemory://observation/obs_mtylqv35_8378f8eee2d6
tags: ["IMAP", "CLI email client", "JSON output", "himalaya", "commandrun"]
timestamp: 2026-09-12T16:31:13.116418+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_113044
importance: 3
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes in JSON format using the Himalaya CLI. The output reveals several IMAP-related warnings during the connection/parsing process but successfully returns a list of email metadata including IDs, subjects, and senders.

## Facts
- Command used: himalaya envelope list --account default -o json
- Fetched 10 recent email envelopes
- Includes warnings from imap_codec and imap_client regarding missing text and unsolicited status responses
- Email subjects include GitHub notifications, Netdata Cloud alerts, and Quora digests

## Concepts
- IMAP
- CLI email client
- JSON output
- himalaya

_Importance: 3 · Confidence: 1_
