---
type: CommandRun
title: Debug E2E tests for expired token role
description: Remote SSH command to inject debug prints into e2e.sh
resource: agentmemory://observation/obs_mxoroajs_83b18684fe87
tags: ["e2e testing", "token expiration", "debug injection", "API error handling", "commandrun"]
timestamp: 2026-12-15T13:58:18.472030+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The user ran a remote debug command via SSH to inspect the output of an end-to-end test script. The investigation revealed that the expired token test is failing because the UI displays a specific API error message instead of the expected simple 'expired' status.

## Facts
- Command injected a debug print into e2e.sh to extract role information.
- Test result: 1 failure found.
- Failure detail: "expired token shows API message (wanted: expired)"
- Actual role output: "role=\"alert\">This reset link has already been used. Request a new one."

## Concepts
- e2e testing
- token expiration
- debug injection
- API error handling

## Files
- `/tmp/cc-reset-test/e2e.sh`
- `/tmp/cc-reset-test/e2e-debug2.sh`

_Importance: 5 · Confidence: 1_
