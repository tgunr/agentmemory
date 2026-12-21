---
type: CommandRun
title: Inspected agentmemory directories on two paths
description: Terminal ls checked /home/davec/data/agentmemory and /beta/ai/agentmemory
resource: agentmemory://observation/obs_mxvmh4oo_2ec84290fca2
tags: ["agentmemory", "directory inspection", "filesystem layout", "commandrun"]
timestamp: 2026-12-20T09:07:09.432184+00:00
source: agentmemory
session_id: local-00c06599f5a0ef2e3cf07aceb210b353359725326315e56a7089d3e9a64b60af
importance: 2
confidence: 1
---
# Summary

A terminal directory listing showed the agentmemory data area under /home/davec/data/agentmemory and a separate project/working copy under /beta/ai/agentmemory. This establishes the current filesystem layout for agentmemory before further work.

## Facts
- Command completed successfully with exit code 0 and no error message in 139 ms.
- HOME is /home/davec.
- /home/davec/data/agentmemory contains agentmemory.nohup, _archive, compose, compose-state, observability, state_store.db, and stream_store.
- /beta/ai/agentmemory contains agentmemory.code-workspace, agentmemory.log, agentmemory-okf, AGENTS.md, assets, benchmark, and CHANGELOG.md.

## Concepts
- agentmemory
- directory inspection
- filesystem layout

## Files
- `/home/davec/data/agentmemory`
- `/beta/ai/agentmemory`
- `/home/davec/data/agentmemory/state_store.db`
- `/beta/ai/agentmemory/agentmemory.code-workspace`

_Importance: 2 · Confidence: 1_
