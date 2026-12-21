---
type: CommandRun
title: Himalaya IMAP authentication failure
description: Terminal command to list email envelopes rejected due to invalid credentials
resource: agentmemory://observation/obs_mxkhgmah_7788ea4174e2
tags: ["IMAP authentication", "himalaya email client", "credential validation failure", "commandrun"]
timestamp: 2026-12-12T14:01:19.577382+00:00
source: agentmemory
session_id: local-ec10e594fafcb1eaa922ad57d9eb3c35ca34b01c639f87328d49f88cfb4201fa
importance: 4
confidence: 1
---
# Summary

A terminal command using the himalaya email client to list envelopes failed with exit code 1 because IMAP authentication via the PLAIN mechanism was rejected due to invalid credentials. The error suggests running with --log-level for more verbose logs. No credentials or secrets were exposed in the output.

## Facts
- Command: himalaya envelope list -a default -s 50 --max-width 220
- Error: IMAP AUTHENTICATE PLAIN failed: NO Invalid credentials (Failure)
- Exit code: 1, duration: 411ms, tool timeout: 70s
- Tool: terminal, status: error, is_error: true

## Concepts
- IMAP authentication
- himalaya email client
- credential validation failure

_Importance: 4 · Confidence: 1_
