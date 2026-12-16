---
type: Error
title: Command Blocked: Dangerous Operation
description: Terminal execution failed due to security policy violation
resource: agentmemory://observation/obs_mxorgzn1_11e2580c58e0
tags: ["command security policy", "dangerous command blocking", "single-query mode", "error"]
timestamp: 2026-12-15T13:52:37.741699+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

The agent attempted to execute a combined command involving SSH remote administration and a local directory deletion. The execution was intercepted and blocked by the system's safety guardrails because it contained a high-risk `rm -rf` operation.

## Facts
- The command attempted to run `rm -rf /tmp/cc-auth` which was flagged as a dangerous deletion in a root path.
- Security policy blocks dangerous commands in single-query mode (-q) when not explicitly approved by a user.
- The command also included an SSH sequence to modify permissions on `/alpha/sites/cc-admin/README.md` and check postfix configurations.

## Concepts
- command security policy
- dangerous command blocking
- single-query mode

## Files
- `/alpha/sites/cc-admin/README.md`
- `/tmp/cc-auth`

_Importance: 5 · Confidence: 1_
