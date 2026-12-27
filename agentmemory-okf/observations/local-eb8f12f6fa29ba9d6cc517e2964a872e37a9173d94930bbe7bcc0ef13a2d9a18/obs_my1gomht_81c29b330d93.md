---
type: CommandRun
title: Amazon session seed script assertion failed
description: Terminal run of the cookie seeding script reached a failed session-id validation but reported ok due to shell echo.
resource: agentmemory://observation/obs_my1gomht_81c29b330d93
tags: ["Python assertion validation", "session cookie validation", "Amazon session seeding", "shell exit code masking", "commandrun"]
timestamp: 2026-12-24T11:11:38.465067+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

The Amazon session seeding script failed an assertion while validating a session identifier from the provided cookie data. Because the command used a trailing echo, the final shell exit code was 0, hiding the assertion failure from the tool status. The session seed did not complete successfully and likely needs cookie/session-id extraction debugging.

## Facts
- Executed /tmp/amazon_seed_session.py using ~/.venvs/amazon-access/bin/python with /tmp/amazon_cookies.json as input.
- Script failed at line 15 with AssertionError: session-id looks wrong, indicating the session-id value was missing or not numeric.
- The shell appended EXIT: 1 because of the trailing echo, so the tool reported status ok and exit_code 0 despite the underlying assertion failure.

## Concepts
- Python assertion validation
- session cookie validation
- Amazon session seeding
- shell exit code masking

## Files
- `/tmp/amazon_seed_session.py`
- `/tmp/amazon_cookies.json`

_Importance: 4 · Confidence: 1_
