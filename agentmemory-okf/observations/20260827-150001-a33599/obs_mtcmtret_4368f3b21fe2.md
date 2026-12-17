---
type: CommandRun
title: Discover session transfer script usage
description: Running transfer_session.py to understand command arguments
resource: agentmemory://observation/obs_mtcmtret_4368f3b21fe2
tags: ["session transfer", "Hermes profiles", "session management", "commandrun"]
timestamp: 2026-08-28T07:30:32.059225+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 3
confidence: 1
---
# Summary

The user executed the session transfer script to inspect its help/usage documentation. This reveals the capability to move active or historical sessions between Hermes profiles and projects.

## Facts
- Script location: /Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py
- Usage pattern: python transfer_session.py <session_id_or_this> <target_profile> [project_name] [source_profile]
- Supports transferring 'this' current session to a target profile

## Concepts
- session transfer
- Hermes profiles
- session management

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

_Importance: 3 · Confidence: 1_
