---
type: CommandRun
title: Search for expired token logic in e2e.sh
description: Running grep via SSH on remote test environment
resource: agentmemory://observation/obs_mxornnu3_67c70bf15ee8
tags: ["e2e testing", "token expiration", "shell scripting", "commandrun"]
timestamp: 2026-12-15T13:57:49.035869+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 4
confidence: 1
---
# Summary

The agent searched the e2e.sh script on a remote server to identify test cases related to expired tokens. This helps locate the specific end-to-end tests for token expiration behavior and API messaging.

## Facts
- Command executed: ssh root@10.1.2.1 'cd /tmp/cc-reset-test; grep -n \"expired token\" e2e.sh'
- Found 3 matches in e2e.sh at lines 86, 91, and 92
- Line 86: # expired token
- Line 91: check \"expired token shows API message\" 'expired' \"$R\"
- Line 92: check \"expired token offers new email link\" 'Request a new reset email' \"$R\"

## Concepts
- e2e testing
- token expiration
- shell scripting

## Files
- `/tmp/cc-reset-test/e2e.sh`

_Importance: 4 · Confidence: 1_
