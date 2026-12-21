---
type: CommandRun
title: session-transfer script rejects "this" without explicit source profile
description: transfer_session.py "this ai" fails and prints usage example
resource: agentmemory://observation/obs_mtcmxum1_bb1a724e57ec
tags: ["session-transfer skill", "profile resolution", "CLI argument validation", "session transfer", "commandrun"]
timestamp: 2026-08-28T07:33:42.831980+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 3
confidence: 1
---
# Summary

The session transfer helper script was invoked with the "this" source keyword and target "ai", but refused because "this" only resolves the current profile implicitly when running inside that profile. The script suggested the corrected form "/session-transfer this ai default", which supplies the source profile explicitly. This matters for the session-transfer skill workflow: commands using "this" must always pass a source profile.

## Facts
- Ran: python3 /Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py this ai (timeout 30)
- Output ERROR: 'this' requires an explicit source profile when not running in that profile.
- Script printed example usage: /session-transfer this ai default
- exit_code reported as 0 with error: null, despite the ERROR message text

## Concepts
- session-transfer skill
- profile resolution
- CLI argument validation
- session transfer

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

_Importance: 3 · Confidence: 1_
