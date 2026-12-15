---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying local email client for recent messages
resource: agentmemory://observation/obs_mxo0zb24_98ca6b289e37
tags: ["CLI email client", "himalaya", "email envelopes", "JSON output", "commandrun"]
timestamp: 2026-12-15T01:31:02.716848+00:00
source: agentmemory
session_id: local-1e1a7c9949a0ac331154645e46faadc9db2d5d89ad074eb7edb14060cf384b79
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to list the 5 most recent email envelopes in JSON format. This provides a snapshot of recent message subjects, senders, and IDs.

## Facts
- Command used: himalaya envelope list --account default --json -s 5
- Retrieved 5 recent email envelopes
- Emails are marked with the 'seen' flag
- Recipients: davec@mac.com

## Concepts
- CLI email client
- himalaya
- email envelopes
- JSON output

_Importance: 2 · Confidence: 1_
