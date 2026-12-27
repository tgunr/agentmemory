---
type: CommandRun
title: Himalaya Gmail envelope search for 2026-12-21
description: Terminal command searched Gmail envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxxre5yq_a234f79b18a7
tags: ["himalaya CLI", "email search", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-21T21:00:21.554868+00:00
source: agentmemory
session_id: local-1b52d22b09d20c1b083db8a84bb53d4ce7bdb20707546bdcd3c5f54f071d06c1
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to search Gmail envelopes for messages dated 2026-12-21, returning multiple emails from various senders. The command completed successfully in 968ms with no errors. Output was filtered via grep and sed before display.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 500 -- "date 2026-12-21" | grep '┆' | sed -n '14,200p'
- Status: ok, duration 968ms, no error
- Task ID: cron:4146a8cc1cca:3ef5e8829ec443608eca230626f8ff30
- Results included emails from davec@mac.com, Google Payments, Atomm, Google Cloud Platform, Quora Digest, VoIP.ms
- Output truncated after displaying approximately 20 email entries

## Concepts
- himalaya CLI
- email search
- Gmail
- terminal command

_Importance: 3 · Confidence: 1_
