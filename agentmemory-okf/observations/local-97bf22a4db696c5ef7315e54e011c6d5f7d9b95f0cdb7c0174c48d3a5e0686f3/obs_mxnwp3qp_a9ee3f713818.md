---
type: CommandRun
title: List email envelopes via himalaya
description: Checking recent messages in default and gmail accounts
resource: agentmemory://observation/obs_mxnwp3qp_a9ee3f713818
tags: ["CLI email management", "himalaya", "JSON output parsing", "email envelopes", "commandrun"]
timestamp: 2026-12-14T23:31:08.209296+00:00
source: agentmemory
session_id: local-97bf22a4db696c5ef7315e54e011c6d5f7d9b95f0cdb7c0174c48d3a5e0686f3
importance: 3
confidence: 1
---
# Summary

The user executed terminal commands to list the most recent email envelopes from the 'default' and 'gmail' accounts using the himalaya CLI. This was done to inspect recent message subjects, senders, and timestamps.

## Facts
- Used `himalaya envelope list` command to retrieve email metadata in JSON format
- Targeted two accounts: 'default' and 'gmail'
- Limited output using `head -c 12000` to manage large JSON payloads
- Envelopes include fields like id, message-id, subject, from, and date

## Concepts
- CLI email management
- himalaya
- JSON output parsing
- email envelopes

## Files
- `N/A`

_Importance: 3 · Confidence: 1_
