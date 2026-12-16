---
type: Error
title: Command execution blocked by safety policy
description: Attempted remote directory deletion via SSH
resource: agentmemory://observation/obs_mxou8g5n_3ba1495d9a4b
tags: ["security policy", "dangerous command blocking", "SSH remote execution", "single-query mode", "error"]
timestamp: 2026-12-15T15:09:58.091469+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 5
confidence: 1
---
# Summary

The terminal tool blocked an attempt to execute a remote 'rm -rf' command over SSH. The security policy prevents dangerous deletions in root paths when running in single-query mode without explicit user intervention.

## Facts
- Command: ssh -o BatchMode=yes root@10.1.2.1 'rm -rf /tmp/cc-e2e-2948540; echo cleaned'
- Error: BLOCKED: Command flagged as dangerous (delete in root path)
- Cause: Single-query mode execution lacks user approval for high-risk commands

## Concepts
- security policy
- dangerous command blocking
- SSH remote execution
- single-query mode

_Importance: 5 · Confidence: 1_
