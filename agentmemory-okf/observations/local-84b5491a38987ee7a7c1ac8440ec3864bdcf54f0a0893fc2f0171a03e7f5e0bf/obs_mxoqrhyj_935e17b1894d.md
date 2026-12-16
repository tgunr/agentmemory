---
type: CommandRun
title: Search Gmail envelopes via Himalaya
description: Executing terminal command to retrieve recent email envelopes
resource: agentmemory://observation/obs_mxoqrhyj_935e17b1894d
tags: ["CLI email client", "himalaya", "envelope search", "Gmail integration", "commandrun"]
timestamp: 2026-12-15T13:32:48.427892+00:00
source: agentmemory
session_id: local-84b5491a38987ee7a7c1ac8440ec3864bdcf54f0a0893fc2f0171a03e7f5e0bf
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to search for Gmail envelopes after 2026-12-13. The search returned three recent messages related to "Hermes Agent".

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 50 --json "after 2026-12-13"
- Found 3 envelopes with subject "Re: Hermes Agent"
- Sender: davec@mac.com; Recipient: davec@polymicro.net
- Timestamps range from 2026-12-15T06:32:05-06:00 to 2026-12-15T06:49:33-06:00

## Concepts
- CLI email client
- himalaya
- envelope search
- Gmail integration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
