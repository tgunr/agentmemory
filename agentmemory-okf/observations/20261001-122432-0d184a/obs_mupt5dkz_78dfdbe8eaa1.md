---
type: Error
title: Command Blocked by Security Scan
description: Attempted inline Python execution via terminal
resource: agentmemory://observation/obs_mupt5dkz_78dfdbe8eaa1
tags: ["security policy", "inline interpreter", "static analysis", "error"]
timestamp: 2026-10-01T17:28:14.333773+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 5
confidence: 1
---
# Summary

The attempt to inspect the package structure and version via a complex inline Python command was intercepted by the security policy. This prevents dynamic execution of code that hasn't been reviewed in a file.

## Facts
- The command attempted to check `imgtagplus` version and inspect module availability using an inline Python script.
- Security scanner blocked the execution due to [HIGH] risk of inline interpreter with suspicious payload.
- The error message suggests writing code to a file instead of using inline `python -c` or adjusting `approvals.single_query_mode`.

## Concepts
- security policy
- inline interpreter
- static analysis

_Importance: 5 · Confidence: 1_
