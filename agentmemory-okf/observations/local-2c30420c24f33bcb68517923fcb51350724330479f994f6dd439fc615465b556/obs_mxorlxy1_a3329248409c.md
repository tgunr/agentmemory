---
type: CommandRun
title: Remote auth e2e run: 25 passed, 1 failed
description: Executed /tmp/cc-reset-test/e2e.sh on 10.1.2.1 via SSH
resource: agentmemory://observation/obs_mxorlxy1_a3329248409c
tags: ["end-to-end tests", "token expiry", "authentication", "SSH", "reset flow", "commandrun"]
timestamp: 2026-12-15T13:56:28.825097+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

A remote end-to-end authentication test suite was run over SSH. Most reset-flow checks pass, but the expired-token API message assertion failed, indicating a likely token-expiry handling gap even though the new-email-link fallback still works.

## Facts
- Ran `ssh root@10.1.2.1 'cd /tmp/cc-reset-test && bash e2e.sh 2>&1' | tail -8` with timeout 180.
- Test result was 25 passed and 1 failed.
- Failure was: expired token shows API message (wanted: expired).
- Expired token still offered a new email link, and that assertion passed.
- Other passing checks included short password minimum-length error, success redirect to login banner, and reused-token API/new-email-link behavior.
- Tool reported status ok, exit_code 0, and duration 820 ms; the pipeline through tail can mask the test failure in the exit code.

## Concepts
- end-to-end tests
- token expiry
- authentication
- SSH
- reset flow

## Files
- `/tmp/cc-reset-test/e2e.sh`

_Importance: 5 · Confidence: 1_
