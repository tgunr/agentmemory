---
type: CommandRun
title: Execute PHP Mailpit Demo Script via SSH
description: Running remote diagnostic script on 10.1.2.1
resource: agentmemory://observation/obs_mxosah7b_0c1c23c7571d
tags: ["Mailpit", "password reset flow", "remote command execution", "PHP validation error", "commandrun"]
timestamp: 2026-12-15T14:15:33.527717+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The agent executed a remote PHP script to test Mailpit integration and password reset flows. The test successfully captured a password reset email but identified a validation error where the reset probe failed due to password length requirements.

## Facts
- Command transferred cc-mailpit-demo.php to remote server via scp
- Executed script as www-data user via runuser
- Caught subject: 'Reset your Carlton TC password'
- live_reset_probe returned 400 error: 'Password must be at least 12 characters.'
- Status code 200 reported for forgotten_status

## Concepts
- Mailpit
- password reset flow
- remote command execution
- PHP validation error

## Files
- `cc-mailpit-demo.php`

_Importance: 5 · Confidence: 1_
