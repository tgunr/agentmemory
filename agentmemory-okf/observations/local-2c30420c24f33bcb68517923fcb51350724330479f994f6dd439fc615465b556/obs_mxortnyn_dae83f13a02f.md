---
type: CommandRun
title: Run E2E tests via SSH/SCP
description: Executing end-to-end test script on remote host
resource: agentmemory://observation/obs_mxortnyn_dae83f13a02f
tags: ["E2E testing", "token expiration", "remote execution", "SSH/SCP", "commandrun"]
timestamp: 2026-12-15T14:02:29.135813+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The agent executed an E2E test suite on a remote server to validate token lifecycle logic. While most tests passed, the expired token test failed because the received API message did not match the expected "expired" string.

## Facts
- Command transfers e2e.sh to 10.1.2.1 and executes it.
- Test suite results: 25 passed, 1 failed.
- Failure case: "expired token shows API message (wanted: expired)".
- The grep for "TOK2" in e2e-fresh.sh returned 0 matches.

## Concepts
- E2E testing
- token expiration
- remote execution
- SSH/SCP

## Files
- `/tmp/cc-reset-test.aT5xlW/e2e.sh`
- `/tmp/cc-reset-test/e2e-fresh.sh`

_Importance: 5 · Confidence: 1_
