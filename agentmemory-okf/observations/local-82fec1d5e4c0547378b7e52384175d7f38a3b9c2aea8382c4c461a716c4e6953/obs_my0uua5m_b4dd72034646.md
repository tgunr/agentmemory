---
type: CommandRun
title: List Gmail inbox envelopes via himalaya CLI
description: Page of 25 recent emails from Gmail account
resource: agentmemory://observation/obs_my0uua5m_b4dd72034646
tags: ["email CLI", "himalaya", "inbox triage", "commandrun"]
timestamp: 2026-12-24T01:00:10.858249+00:00
source: agentmemory
session_id: local-82fec1d5e4c0547378b7e52384175d7f38a3b9c2aea8382c4c461a716c4e6953
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list the most recent 25 email envelopes from the Gmail account. Results include a thread of "Re: Hermes Agent" replies from davec@mac.com and various newsletter/marketing messages. Output was truncated before showing all 25 entries.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25
- Account used: gmail
- Multiple "Re: Hermes Agent" emails from davec@mac.com (IDs 114968, 114965, 114963, 114962, 114955, 114953)
- Other senders: Quora Suggested Spaces/Digest, Kilo, MyMiniFactory, Atomm, VoIP.ms
- Output truncated after ~13 rows of the 25 requested

## Concepts
- email CLI
- himalaya
- inbox triage

_Importance: 2 · Confidence: 1_
