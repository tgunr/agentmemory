---
type: CommandRun
title: List email envelopes via himalaya
description: Querying 'default' and 'gmail' accounts for inbox messages
resource: agentmemory://observation/obs_mxomfa7e_6d3b166c1df1
tags: ["CLI email client", "himalaya", "email envelope", "IMAP", "commandrun"]
timestamp: 2026-12-15T11:31:20.042931+00:00
source: agentmemory
session_id: local-907036bd9dd526e4e9e48d4146e7140b6594d809fd365a4ca45ad02ff26e4f3a
importance: 3
confidence: 1
---
# Summary

The agent executed terminal commands to list the first page of email envelopes from two different accounts using the himalaya CLI. This was done to inspect recent incoming mail and their metadata.

## Facts
- Command used: himalaya envelope list -a [account] -m INBOX -p 1 -s 25 --json
- Accounts queried: 'default' and 'gmail'
- Output contains JSON list of envelopes including id, message-id, subject, from, and date
- Recent messages include subjects related to Kickstargogo, History Facts, Onefinity CNC, USAA, and AI Supremacy

## Concepts
- CLI email client
- himalaya
- email envelope
- IMAP

## Files
- `N/A`

_Importance: 3 · Confidence: 1_
