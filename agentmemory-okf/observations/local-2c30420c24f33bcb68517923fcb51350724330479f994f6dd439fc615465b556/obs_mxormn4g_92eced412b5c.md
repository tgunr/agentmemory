---
type: CommandRun
title: Run E2E test suite via SSH
description: Executing debugged end-to-end tests on remote server
resource: agentmemory://observation/obs_mxormn4g_92eced412b5c
tags: ["e2e testing", "token expiration", "remote command execution", "SSH", "commandrun"]
timestamp: 2026-12-15T13:57:01.456934+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The agent executed a modified version of the e2e.sh script on a remote server to debug a test failure. The output confirms that while most tests pass, the expired token check is failing to return the expected "expired" string.

## Facts
- Command executed via SSH on root@10.1.2.1
- Test suite located in /tmp/cc-reset-test
- Test result: 25 passed, 1 failed
- Failure: "expired token shows API message" expected "expired"

## Concepts
- e2e testing
- token expiration
- remote command execution
- SSH

## Files
- `/tmp/cc-reset-test/e2e.sh`
- `/tmp/cc-reset-test/e2e-debug.sh`

_Importance: 5 · Confidence: 1_
