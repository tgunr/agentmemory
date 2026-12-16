---
type: CommandRun
title: Search email envelopes
description: Using himalaya CLI to filter messages from mac.com
resource: agentmemory://observation/obs_mxoxbx7w_933ca1d23746
tags: ["CLI email client", "himalaya", "envelope search", "commandrun"]
timestamp: 2026-12-15T16:36:39.020065+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the himalaya CLI to search for email envelopes associated with the gmail account. The search returned recent messages from mac.com related to the subject "Hermes Agent".

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 100 --json "from mac.com"
- Found 3 envelopes matching the criteria
- Emails are from davec@mac.com to davec@polymicro.net regarding "Re: Hermes Agent"
- Envelope IDs: 114520, 114514, 114512

## Concepts
- CLI email client
- himalaya
- envelope search

_Importance: 3 · Confidence: 1_
