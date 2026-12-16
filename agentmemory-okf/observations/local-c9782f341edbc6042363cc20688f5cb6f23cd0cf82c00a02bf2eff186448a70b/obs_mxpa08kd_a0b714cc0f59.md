---
type: CommandRun
title: List Gmail envelopes using Himalaya
description: Executing terminal command to inspect email account
resource: agentmemory://observation/obs_mxpa08kd_a0b714cc0f59
tags: ["CLI email client", "himalaya", "email envelope", "commandrun"]
timestamp: 2026-12-15T22:31:28.861915+00:00
source: agentmemory
session_id: local-c9782f341edbc6042363cc20688f5cb6f23cd0cf82c00a02bf2eff186448a70b
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command via the Himalaya CLI to list the most recent email envelopes in their Gmail account. This provides a high-level overview of recent communication and security alerts.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account gmail
- Retrieved top 20 email envelopes (truncated in output)
- Identified recent emails regarding 'Hermes Agent', 'Maker Forums', 'Google Business Profile', and 'Security alert'
- Email IDs range from 114530 to 114538 in the displayed slice

## Concepts
- CLI email client
- himalaya
- email envelope

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
