---
type: CommandRun
title: Search Gmail envelopes via Himalaya
description: Using himalaya CLI to query messages for 2026-12-15
resource: agentmemory://observation/obs_mxop2aq1_48e42f79e79f
tags: ["CLI email search", "himalaya", "envelope search", "commandrun"]
timestamp: 2026-12-15T12:45:13.033620+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to search for Gmail envelopes dated 2026-12-15. The search returned two specific email messages related to "Hermes Agent".

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --json "date 2026-12-15"
- Found two envelopes with subject "Re: Hermes Agent"
- Sender: davec@mac.com; Recipient: davec@polymicro.net
- Message IDs: hermes-ab7b006d7ef7@mac.com and hermes-fb14812b2627@mac.com

## Concepts
- CLI email search
- himalaya
- envelope search

_Importance: 3 · Confidence: 1_
