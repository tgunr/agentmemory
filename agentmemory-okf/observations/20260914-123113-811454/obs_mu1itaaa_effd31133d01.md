---
type: CommandRun
title: SSH find command timed out on pve.local
description: Searching for state.db* files exceeded 30s timeout
resource: agentmemory://observation/obs_mu1itaaa_effd31133d01
tags: ["SSH command execution", "command timeout", "find file search", "commandrun"]
timestamp: 2026-09-14T17:32:25.793706+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to locate state.db* files via SSH on pve.local but timed out after 30 seconds with exit code 124. The full filesystem find likely took too long to complete within the allowed window.

## Facts
- Command: ssh pve.local 'find / -name "state.db*" 2>/dev/null | head -20'
- Timeout: 30 seconds
- Exit code: 124
- Hint: increase timeout= (max 600s foreground) or use background=true with notify_on_complete=true

## Concepts
- SSH command execution
- command timeout
- find file search

_Importance: 2 · Confidence: 1_
