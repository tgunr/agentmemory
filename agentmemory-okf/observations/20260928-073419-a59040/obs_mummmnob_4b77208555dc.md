---
type: Error
title: Terminal command blocked by security scan
description: Attempted to pipe hermes cron output to python3 for filtering
resource: agentmemory://observation/obs_mummmnob_4b77208555dc
tags: ["security scan", "command injection prevention", "pipe to interpreter", "hermes cron", "error"]
timestamp: 2026-09-29T12:02:24.728006+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The attempt to filter cron job data using a Python one-liner via a pipe was intercepted by the security scanner. The system requires avoiding pipes to interpreters or configuring single_query_mode to bypass this restriction.

## Facts
- Command: hermes cron list --json | python3
- Security policy: Pipe to interpreter (python3) is blocked to prevent unreviewed code execution
- Exit code: -1

## Concepts
- security scan
- command injection prevention
- pipe to interpreter
- hermes cron

_Importance: 5 · Confidence: 1_
