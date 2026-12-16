---
type: CommandRun
title: Run End-to-End Auth Tests
description: Executing PHP E2E test suite via SSH
resource: agentmemory://observation/obs_mxou7acf_5cb1c9421f34
tags: ["E2E testing", "PHP testing", "SSH remote execution", "authentication testing", "commandrun"]
timestamp: 2026-12-15T15:09:03.903050+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 6
confidence: 1
---
# Summary

The agent ran the end-to-end authentication test suite using a PHP script. The tests yielded a high failure rate (18 failed vs 14 passed), indicating a regression or existing issue in the auth module.

## Facts
- Command executed via SSH on 10.1.2.1 as user www-data
- Test results: 14 passed, 18 failed
- Sandbox directory: /tmp/cc-e2e-2948540
- Environment variable CC_E2E_KEEP=1 was used to preserve the sandbox

## Concepts
- E2E testing
- PHP testing
- SSH remote execution
- authentication testing

## Files
- `/alpha/sites/cc/auth/auth.e2e.test.php`
- `/tmp/cc-e2e-2948540`

_Importance: 6 · Confidence: 1_
