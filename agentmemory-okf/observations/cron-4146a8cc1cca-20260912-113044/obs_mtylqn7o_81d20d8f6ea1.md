---
type: CommandRun
title: List Himalaya email envelopes
description: Retrieving recent email metadata via himalaya CLI
resource: agentmemory://observation/obs_mtylqn7o_81d20d8f6ea1
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "JSON output", "commandrun"]
timestamp: 2026-09-12T16:31:02.914155+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_113044
importance: 3
confidence: 1
---
# Summary

The user ran the himalaya CLI to list email envelopes in JSON format. The command returned several IMAP protocol warnings during execution, but successfully provided a list of recent email metadata.

## Facts
- Command executed: himalaya envelope list --account default -o json
- IMAP warnings observed: imap_codec missing text and missing UNSEEN OK untagged response
- Recent emails include subjects related to Quora Digest, Google security alerts, Nextdoor, and Netdata Cloud alerts
- Email IDs range from 112193 to 112202

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- JSON output

_Importance: 3 · Confidence: 1_
