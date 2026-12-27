---
type: CommandRun
title: Nightly log check and AgentMemory health verification
description: Cron task cron:df2ba22a5941:f0cd9a509f7a4bf6b8be6e19dfbab18a via terminal
resource: agentmemory://observation/obs_my1d1aak_e6083eb95810
tags: ["nightly log", "AgentMemory health check", "indexer idempotency", "compose exit status 134", "cron task", "commandrun"]
timestamp: 2026-12-24T09:29:30.716913+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

A cron-triggered terminal command inspected the nightly log, verified AgentMemory health via localhost API, and checked for indexer crashes. The last nightly run processed 1507 documents with only 2 newly indexed, while AgentMemory reported healthy status despite previous unexpected exits (status 134) in the compose log.

## Facts
- Terminal command completed in 1163ms with exit_code 0 and no error
- Nightly log last entry at 2026-12-24T09:28:44Z; previous entries on 2026-12-21 and 2026-12-23
- Last run processed 1507 unified_docs, 1506 hermes_sessions, 1 kilo_task; output dir /home/davec/data/okf/bundle
- Indexer indexed 2 docs, skipped 1505 (idempotent), failed 0; total sessions 10983 across 22 pages, 10736 distillable
- Source dirs /tmp/chatgpt-export/User Online Activity and /home/davec/data/okf/raw/chatgpt not found; converted=0 errors=0
- AgentMemory health: status healthy, rss_MB 2220, heapUsed_MB 828, uptime_s 223
- Compose log shows agentmemory exited unexpectedly (exit status 134) at lines 2361 and 2371
- Indexer process (pid 2034218) started detached; notes dir /home/davec/.startup/basic-memory/summary/agentmemory

## Concepts
- nightly log
- AgentMemory health check
- indexer idempotency
- compose exit status 134
- cron task

## Files
- `/home/davec/data/okf/nightly.log`
- `/home/davec/.agentmemory/.env`
- `/home/davec/.agentmemory/compose-3111.log`
- `/home/davec/data/okf/bundle`
- `/home/davec/data/okf/incoming/abacus`
- `/home/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 5 · Confidence: 1_
