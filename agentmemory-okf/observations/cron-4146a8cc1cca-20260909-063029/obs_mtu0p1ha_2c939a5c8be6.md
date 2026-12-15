---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing himalaya envelope list command
resource: agentmemory://observation/obs_mtu0p1ha_2c939a5c8be6
tags: ["IMAP", "email envelope", "CLI", "himalaya", "commandrun"]
timestamp: 2026-09-09T11:30:51.448101+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_063029
importance: 3
confidence: 1
---
# Summary

The user listed email envelopes using the Himalaya CLI. The command returned one email from Quora Digest, though the logs showed several IMAP codec and task resolver warnings during the connection process.

## Facts
- Command: himalaya envelope list --account default -o json
- Output contains one email with ID 112131 from Quora Digest
- IMAP warnings detected regarding missing text and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP
- email envelope
- CLI
- himalaya

_Importance: 3 · Confidence: 1_
