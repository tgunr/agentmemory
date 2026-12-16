---
type: Error
title: Terminal Command Blocked
description: Dangerous command execution prevented by safety policy
resource: agentmemory://observation/obs_mxos82oh_8d4265e99a78
tags: ["security policy enforcement", "single-query mode", "remote command execution", "shell injection prevention", "error"]
timestamp: 2026-12-15T14:13:41.393075+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 7
confidence: 1
---
# Summary

An attempt to run a complex shell command involving SSH, SCP, and file manipulation was intercepted by the security engine. The command was flagged as dangerous due to its intent to modify files in a root directory during an automated turn.

## Facts
- Command attempted to perform file operations and remote execution via SSH on root@10.1.2.1
- The command included deleting/modifying files in a root-level path (/alpha/sites/cc/)
- The execution was blocked because it was running in single-query mode without user approval
- Safety policy requires 'approvals.single_query_mode: approve' in config.yaml to allow such commands

## Concepts
- security policy enforcement
- single-query mode
- remote command execution
- shell injection prevention

## Files
- `/alpha/sites/cc/.htaccess`

_Importance: 7 · Confidence: 1_
