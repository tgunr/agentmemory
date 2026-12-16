---
type: CommandRun
title: Run e2e.sh for token expiration tests
description: SSH into remote host to modify and execute test script
resource: agentmemory://observation/obs_mxorrrtn_da34bf7d3211
tags: ["e2e testing", "token expiration", "sed command substitution", "remote command execution", "commandrun"]
timestamp: 2026-12-15T14:01:00.827630+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

A remote command was executed via SSH to update an end-to-end test script using sed, specifically modifying the curl command to grep for specific error messages. The script execution revealed a failure in the expired token validation logic.

## Facts
- Target host: root@10.1.2.1
- Directory: /tmp/cc-reset-test
- Script: e2e.sh
- Test failure: "expired token shows API message (wanted: expired)"
- Test results: 25 passed, 1 failed

## Concepts
- e2e testing
- token expiration
- sed command substitution
- remote command execution

## Files
- `/tmp/cc-reset-test/e2e.sh`

_Importance: 5 · Confidence: 1_
