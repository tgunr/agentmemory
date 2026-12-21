---
type: CommandRun
title: SSH Node and Hermes.app discovery timed out
description: Remote SSH probe on pro.local exceeded the 10s terminal timeout
resource: agentmemory://observation/obs_mu9ok27g_cb8ad90e5f5c
tags: ["SSH", "Node.js binary discovery", "command timeout", "Hermes.app", "commandrun"]
timestamp: 2026-09-20T10:35:22.537444+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 3
confidence: 1
---
# Summary

An SSH probe was run to locate Node.js binaries on pro.local and inspect Hermes.app resources. It exceeded the 10s timeout before returning results, so no paths or directory listings were obtained. This prevents verification of remote Node availability and the Hermes resource layout.

## Facts
- Ran an SSH command to pro.local with ConnectTimeout=5 and BatchMode=yes
- The command searched /usr/local, /opt/homebrew, and /Applications for a file named node and printed up to 5 results
- It also attempted to list /Applications/Hermes.app/Contents/Resources/ up to 10 entries
- The terminal command timed out after 10s and returned exit_code 124 with no command output

## Concepts
- SSH
- Node.js binary discovery
- command timeout
- Hermes.app

## Files
- `/Applications/Hermes.app/Contents/Resources/`

_Importance: 3 · Confidence: 1_
