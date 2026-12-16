---
type: Error
title: Terminal Command Blocked
description: Attempted dangerous recursive delete command
resource: agentmemory://observation/obs_mxoogk4y_226b679d77bd
tags: ["recursive delete", "security policy", "command blocking", "single-query mode", "error"]
timestamp: 2026-12-15T12:28:18.802407+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The agent attempted to perform a bulk cleanup of multiple directories and files using rm -rf. The execution was intercepted by the security engine because recursive deletes are prohibited in automated single-query modes to prevent accidental data loss.

## Facts
- Command 'rm -rf site site2 site2-pristine live test-env __pycache__ check-admin-lib.php; ls -la' was blocked by security policy.
- The block occurred because the command was flagged as a dangerous recursive delete during a single-query run without user approval.
- The system requires 'approvals.single_query_mode: approve' in config.yaml to allow such commands in this mode.

## Concepts
- recursive delete
- security policy
- command blocking
- single-query mode

_Importance: 5 · Confidence: 1_
