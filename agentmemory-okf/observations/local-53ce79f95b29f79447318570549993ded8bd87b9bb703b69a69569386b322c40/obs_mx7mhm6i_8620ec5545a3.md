---
type: CommandRun
title: IMAP authentication failure with Himalaya
description: Attempted to list envelopes via terminal command
resource: agentmemory://observation/obs_mx7mhm6i_8620ec5545a3
tags: ["IMAP authentication", "himalaya CLI", "AUTHENICATE PLAIN", "commandrun"]
timestamp: 2026-12-03T14:01:03.882901+00:00
source: agentmemory
session_id: local-53ce79f95b29f79447318570549993ded8bd87b9bb703b69a69569386b322c40
importance: 5
confidence: 1
---
# Summary

The user attempted to use the Himalaya CLI to list mail envelopes, but the command failed due to invalid IMAP credentials. This prevents access to the mail server during this operation.

## Facts
- Command executed: himalaya envelope list -s 18 -w 190
- Error: IMAP AUTHENTICATE PLAIN failed: NO Invalid credentials (Failure)
- Exit code: 1

## Concepts
- IMAP authentication
- himalaya CLI
- AUTHENICATE PLAIN

_Importance: 5 · Confidence: 1_
