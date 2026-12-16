---
type: CommandRun
title: Search Gmail for security alerts
description: Running himalaya CLI to find specific email envelopes
resource: agentmemory://observation/obs_mxp908re_c71b10432ea0
tags: ["CLI email client", "himalaya", "Gmail search", "commandrun"]
timestamp: 2026-12-15T22:03:29.498983+00:00
source: agentmemory
session_id: local-05460210b05f9fdd26b6a198d6304a212b426ed82899207a632ec6f38037a1dd
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command using the himalaya CLI to search for Gmail messages with the subject "Security alert". The search returned three recent security alerts from Google dated 2026-12-15.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 5 --json "subject \"Security alert\""
- Found 3 envelopes with subject "Security alert" from no-reply@accounts.google.com
- Envelopes IDs: 114534, 114533, 114532
- Recipient: davec@carltontc.com

## Concepts
- CLI email client
- himalaya
- Gmail search

_Importance: 2 · Confidence: 1_
