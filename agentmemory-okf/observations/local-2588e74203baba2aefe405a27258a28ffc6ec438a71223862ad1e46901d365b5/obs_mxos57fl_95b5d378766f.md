---
type: CommandRun
title: Run mail.test.php via SSH
description: Executing authentication mail test suite on remote server
resource: agentmemory://observation/obs_mxos57fl_95b5d378766f
tags: ["SMTP security", "token security", "multipart/alternative", "header injection prevention", "PHP testing", "commandrun"]
timestamp: 2026-12-15T14:11:27.585946+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 7
confidence: 1
---
# Summary

The automated test suite for the authentication mail system was executed remotely. While most security and formatting checks passed, the tests identified two critical failures regarding token handling and recognition in the caught mail.

## Facts
- Command executed via SSH on root@10.1.2.1 in /alpha/sites/cc/auth
- Test suite results: 48 passed, 2 failed
- Failure 1: Caught mail carries a 32-byte token
- Failure 2: Caught token is recognised (weak-password policy error, not invalid)
- Test covers multipart/alternative, SMTP security, logging redaction, and header injection prevention

## Concepts
- SMTP security
- token security
- multipart/alternative
- header injection prevention
- PHP testing

## Files
- `/alpha/sites/cc/auth/mail.test.php`

_Importance: 7 · Confidence: 1_
