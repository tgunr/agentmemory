---
type: Error
title: Blocked command: recursive delete in __pycache__ cleanup
description: Build-and-test pipeline blocked in single-query mode
resource: agentmemory://observation/obs_mxw39adq_b33a6bac2dfd
tags: ["single-query mode safety", "recursive delete guard", "build pipeline", "error"]
timestamp: 2026-12-20T16:56:57.038964+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

A build pipeline command was blocked because it used find ... -exec rm -r to delete __pycache__ directories. The recursive delete triggered the dangerous-command guard in single-query mode, preventing the tarball creation and test run. An alternative approach avoiding recursive delete is needed, or config approval must be enabled.

## Facts
- Command blocked by safety guard: recursive delete (rm -r) detected
- Working directory: /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base
- Command intended to remove __pycache__ directories, create dist/, tarball opportunity-scanner-daily-runner-0.3.0.tar.gz, extract to temp dir, and run unittest discover
- Execution mode: single-query (-q) Hermes turn without user present to approve dangerous commands
- Config option approvals.single_query_mode: approve would allow dangerous commands in this mode

## Concepts
- single-query mode safety
- recursive delete guard
- build pipeline

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base`

_Importance: 5 · Confidence: 1_
