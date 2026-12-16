---
type: CommandRun
title: List email envelopes via Himalaya
description: Checking recent messages using himalaya CLI
resource: agentmemory://observation/obs_mtymtg2u_3553b244cf2e
tags: ["IMAP protocol", "email envelope", "CLI email client", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-12T17:01:13.250741+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_120049
importance: 2
confidence: 1
---
# Summary

The user ran a command to list email envelopes for the current date using the Himalaya CLI. The command returned a list of recent emails but also surfaced several IMAP protocol warnings related to untagged responses and missing text fields.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-12
- Output contains IMAP warnings regarding missing text in responses and unsolicited HIGHESTMODSEQ status
- Recent emails include security alerts, netdata cloud monitoring alerts, and Quora digests
- IMAP client warnings: imap_codec::response and imap_client::tasks::resolver

## Concepts
- IMAP protocol
- email envelope
- CLI email client
- himalaya
- imap_codec

_Importance: 2 · Confidence: 1_
