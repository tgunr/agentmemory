---
type: CommandRun
title: himalaya envelope list failed
description: Attempting to list email envelopes via CLI
resource: agentmemory://observation/obs_mxg75idi_9aae5f45b869
tags: ["IMAP authentication", "CLI error", "himalaya CLI", "Invalid credentials", "commandrun"]
timestamp: 2026-12-09T14:01:40.422232+00:00
source: agentmemory
session_id: local-35e4da960e0a3d8c9e3d9289a4badb86946493f309283e84600df9a0c7854cb8
importance: 5
confidence: 1
---
# Summary

The attempt to list email envelopes using the himalaya CLI tool failed due to authentication errors. The IMAP server rejected the credentials provided for the 'default' account.

## Facts
- Command executed: himalaya envelope list --account default --page-size 50 --json
- Error: IMAP AUTHENTICATE PLAIN failed: NO Invalid credentials (Failure)
- Exit code: 1

## Concepts
- IMAP authentication
- CLI error
- himalaya CLI
- Invalid credentials

_Importance: 5 · Confidence: 1_
