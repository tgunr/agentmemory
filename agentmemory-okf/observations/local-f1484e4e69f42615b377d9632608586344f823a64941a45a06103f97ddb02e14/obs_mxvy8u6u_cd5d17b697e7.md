---
type: file_edit
title: Patched mirror-okf.sh to redirect AgentMemory store to pve tunnel
description: /Volumes/AI/agentmemory-hooks/mirror-okf.sh modified via execute_code
resource: agentmemory://observation/obs_mxvy8u6u_cd5d17b697e7
tags: ["shell environment variable override", "SSH tunnel", "HTTP paging via tunnel", "timestamped backup", "file_edit"]
timestamp: 2026-12-20T14:36:37.974512+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A Python snippet backed up and edited mirror-okf.sh, swapping the AM_STORE_DIR default to a nonexistent local path because AgentMemory relocated to pve (10.1.2.1:3111) reachable via an SSH tunnel. The direct-read local store is now a frozen archive; reads go through HTTP paging over the tunnel instead. The patch applied cleanly and printed "patched".

## Facts
- Created timestamped backup: mirror-okf.sh.bak-am-pve-YYYYMMDD-HHMMSS
- Replaced AM_STORE_DIR default from $HOME/data/agentmemory/data/state_store.db to /nonexistent-agentmemory-store-moved-to-pve
- Change dated 2026-12-20: AgentMemory moved to pve (10.1.2.1:3111) behind ssh tunnel com.davec.agentmemory-tunnel
- Direct-read path disabled; store now accessed via HTTP paging through the tunnel
- Execution succeeded with exit code 0 and printed "patched"

## Concepts
- shell environment variable override
- SSH tunnel
- HTTP paging via tunnel
- timestamped backup

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
