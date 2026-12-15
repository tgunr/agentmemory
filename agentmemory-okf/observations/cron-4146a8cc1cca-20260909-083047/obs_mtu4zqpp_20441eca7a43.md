---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Querying IMAP envelopes for the default account
resource: agentmemory://observation/obs_mtu4zqpp_20441eca7a43
tags: ["IMAP protocol", "CLI email client", "JSON output", "himalaya", "commandrun"]
timestamp: 2026-09-09T13:31:09.175028+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_083047
importance: 2
confidence: 1
---
# Summary

The user executed a Himalaya CLI command to list email envelopes in JSON format. The output provided a snapshot of recent email headers and included some IMAP protocol warnings during the connection process.

## Facts
- Used `himalaya envelope list --account default -o json` to retrieve email metadata.
- Command output contains warnings regarding imap_codec and imap_client tasks (missing text or untagged responses).
- Retrieved a list of emails including subjects, senders, and timestamps.
- Identified recent notifications from GitHub (`tgunr/warp`, `tgunr/hermes-agent`) and Makera.

## Concepts
- IMAP protocol
- CLI email client
- JSON output
- himalaya

_Importance: 2 · Confidence: 1_
