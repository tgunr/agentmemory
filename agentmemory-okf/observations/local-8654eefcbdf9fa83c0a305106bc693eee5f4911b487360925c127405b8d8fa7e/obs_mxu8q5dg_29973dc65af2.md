---
type: CommandRun
title: Archived agentmemory data directories from /opt to /alpha
description: Shell command created /alpha/data/agentmemory/_archive and moved old data directories
resource: agentmemory://observation/obs_mxu8q5dg_29973dc65af2
tags: ["ZFS", "agentmemory", "data archival", "shell file operations", "MCP server data directory", "commandrun"]
timestamp: 2026-12-19T09:54:29.428194+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 7
confidence: 1
---
# Summary

A shell command checked the backing store for /opt, created an archive directory under /alpha/data/agentmemory, and moved three old agentmemory data directories into it. The archived data sizes were 300M, 4.2M, and 284K. /opt/mcp/agentmemory remains the source tree while /alpha/data/agentmemory holds runtime state and the archived data.

## Facts
- /opt is backed by ZFS source rpool/ROOT/pve-1 with fstype zfs.
- Created /alpha/data/agentmemory/_archive and moved /opt/mcp/agentmemory/data to /alpha/data/agentmemory/_archive/opt-data-20261219 (300M).
- Moved /opt/mcp/agentmemory/data.old to /alpha/data/agentmemory/_archive/opt-data.old-20261219 (4.2M).
- Moved /opt/mcp/agentmemory/data.migrated to /alpha/data/agentmemory/_archive/opt-data.migrated-20261219 (284K).
- /alpha/data/agentmemory contains agentmemory.nohup, _archive, compose, compose-state, observability, state_store.db, and stream_store.
- /opt/mcp/agentmemory remains a source tree including README.md, package.json, packages, src, docs, and related project files; the moved data directories are not present in that listing.
- Command completed successfully with exit code 0 and duration 9559 ms.

## Concepts
- ZFS
- agentmemory
- data archival
- shell file operations
- MCP server data directory

## Files
- `/alpha/data/agentmemory`
- `/alpha/data/agentmemory/_archive`
- `/alpha/data/agentmemory/_archive/opt-data-20261219`
- `/alpha/data/agentmemory/_archive/opt-data.old-20261219`
- `/alpha/data/agentmemory/_archive/opt-data.migrated-20261219`
- `/opt/mcp/agentmemory`

_Importance: 7 · Confidence: 1_
