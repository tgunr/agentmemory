---
type: CommandRun
title: E2E Test Execution Failure
description: Remote execution of e2e.sh via SSH/SCP
resource: agentmemory://observation/obs_mxos3mi1_bc527a6fdfab
tags: ["end-to-end testing", "password reset flow", "token reuse protection", "e2e testing", "commandrun"]
timestamp: 2026-12-15T14:10:13.801554+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

An end-to-end test suite for the password reset flow was executed on a remote server. The tests passed for most scenarios including CSRF, accessibility, and email validation, but failed specifically on the error message returned when a token is reused.

## Facts
- Command: scp /tmp/cc-reset-test.aT5xlW/e2e.sh root@10.1.2.1:/tmp/cc-reset-test/e2e.sh && ssh root@10.1.2.1 'cd /tmp/cc-reset-test && bash e2e.sh'
- Test results: 28 passed, 1 failed
- Failure: 'reused token shows the API message (wanted: already been used)'
- Exit code: 1

## Concepts
- end-to-end testing
- password reset flow
- token reuse protection
- e2e testing

## Files
- `/tmp/cc-reset-test.aT5xlW/e2e.sh`

_Importance: 5 · Confidence: 1_
