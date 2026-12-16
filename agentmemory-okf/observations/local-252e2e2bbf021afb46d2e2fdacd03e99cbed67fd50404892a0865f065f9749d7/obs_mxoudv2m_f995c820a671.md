---
type: CommandRun
title: Run authentication and mail unit tests via SSH
description: Executing PHP test scripts on remote server 10.1.2.1
resource: agentmemory://observation/obs_mxoudv2m_f995c820a671
tags: ["PHP unit testing", "SSH remote execution", "shell environment error", "su user switching", "commandrun"]
timestamp: 2026-12-15T15:14:10.702982+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 5
confidence: 1
---
# Summary

The agent executed remote PHP unit tests for authentication and mailing components. While auth tests passed completely, the mail tests failed on 2 cases, and both test suites reported missing 'rm' command errors in the shell environment.

## Facts
- Command executed via SSH as root, switching to www-data user for script execution
- Environment variable CC_ADMIN_DATA_DIR set to /tmp/cc-unit-data
- auth.test.php results: 23 passed, 0 failed
- mail.test.php results: 52 passed, 2 failed
- Error 'sh: 1: rm: not found' encountered during test execution

## Concepts
- PHP unit testing
- SSH remote execution
- shell environment error
- su user switching

## Files
- `/alpha/sites/cc/auth/auth.test.php`
- `/alpha/sites/cc/auth/mail.test.php`

_Importance: 5 · Confidence: 1_
