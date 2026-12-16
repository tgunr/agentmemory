---
type: CommandRun
title: Run E2E tests for expired token reset
description: Debugging role.alert messages in e2e.sh
resource: agentmemory://observation/obs_mxorr5x5_ea800a8b285c
tags: ["E2E testing", "token expiration", "regression testing", "error message validation", "commandrun"]
timestamp: 2026-12-15T14:00:32.441388+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The user ran a modified E2E test script to inspect alert messages during an expired token reset flow. The test failed because the UI displays a user-friendly sentence instead of the expected machine-readable 'expired' string.

## Facts
- Command executed via SSH on 10.1.2.1 in /tmp/cc-reset-test
- Test suite reported 25 passed, 1 failed
- Failure: expired token shows API message "This reset link has already been used. Request a new one." instead of the expected "expired"
- Regex extraction from /tmp/cc-dbg.txt confirmed the alert message content

## Concepts
- E2E testing
- token expiration
- regression testing
- error message validation

## Files
- `/tmp/cc-reset-test/e2e.sh`
- `/tmp/cc-dbg.txt`

_Importance: 5 · Confidence: 1_
