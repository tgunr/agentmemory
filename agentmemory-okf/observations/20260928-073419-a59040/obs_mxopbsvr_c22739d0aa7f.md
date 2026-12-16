---
type: CommandRun
title: SSH find command timed out
description: Remote directory search for 'agentmemory' on pve.root
resource: agentmemory://observation/obs_mxopbsvr_c22739d0aa7f
tags: ["SSH command execution", "Command timeout", "Linux filesystem search", "commandrun"]
timestamp: 2026-12-15T12:52:36.471358+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

An attempt to locate directories named 'agentmemory' via SSH on the remote host 'pve.root' failed because the command exceeded its allocated timeout. The search is likely too heavy for a 25-second window or the network latency is too high.

## Facts
- Command: timeout 25 ssh -o ConnectTimeout=10 pve.root 'find / -maxdepth 5 -type d -name "agentmemory" -not -path "*/proc/*" 2>/dev/null | head -5'
- Exit code 124 indicates the command timed out
- The operation was interrupted after 25 seconds

## Concepts
- SSH command execution
- Command timeout
- Linux filesystem search

_Importance: 3 · Confidence: 1_
