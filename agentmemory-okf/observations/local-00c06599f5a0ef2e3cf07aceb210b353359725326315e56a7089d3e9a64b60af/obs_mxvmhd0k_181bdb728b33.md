---
type: CommandRun
title: Check environment and agentmemory storage paths
description: Terminal probe of user, HOME, and memory directory layout
resource: agentmemory://observation/obs_mxvmhd0k_181bdb728b33
tags: ["filesystem layout", "ZFS mount", "agent memory storage", "environment check", "commandrun"]
timestamp: 2026-12-20T09:07:20.228416+00:00
source: agentmemory
session_id: local-00c06599f5a0ef2e3cf07aceb210b353359725326315e56a7089d3e9a64b60af
importance: 2
confidence: 1
---
# Summary

A routine environment check confirmed the shell user, HOME, and the existence of the agentmemory directories under /home/davec/data. The output also revealed a ZFS mount at /alpha/data/agentmemory, which is relevant for understanding where agent memory data actually resides.

## Facts
- Working directory is /home/davec; running as uid=501(davec) with groups including sudo, docker, adm, kvm, ollama, plex.
- HOME=/home/davec; /home/davec/data exists and /home/davec/data/agentmemory exists.
- ZFS dataset mounted at /alpha/data/agentmemory (rw,noatime,xattr,posixacl,caseinsensitive), suggesting agentmemory is backed by that dataset.
- Command completed with exit_code 0 and no error.

## Concepts
- filesystem layout
- ZFS mount
- agent memory storage
- environment check

## Files
- `/home/davec/data/agentmemory`
- `/alpha/data/agentmemory`

_Importance: 2 · Confidence: 1_
