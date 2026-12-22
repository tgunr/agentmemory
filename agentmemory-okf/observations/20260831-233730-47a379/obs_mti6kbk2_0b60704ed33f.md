---
type: CommandRun
title: Discovery of hermes/okf data locations and AM service status
description: Terminal survey of plan files, claude exports, okf bundles, and localhost:3100 health
resource: agentmemory://observation/obs_mti6kbk2_0b60704ed33f
tags: ["hermes-okf", "claude export", "OKF bundles", "agent memory", "session consolidation plan", "health check", "commandrun"]
timestamp: 2026-09-01T04:41:54.816202+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 4
confidence: 1
---
# Summary

A discovery command surveyed the filesystem for hermes plans, claude export locations, okf adapters/bundles, and the AM service health. It found a session consolidation plan, claude export zips and raw data, dated hermes-okf tar.gz archives, agent memory binary event files, and confirmed the AM service is not running on port 3100.

## Facts
- Session consolidation plan found at ~/.hermes/plans/session-consolidation-plan.md (5887 bytes, Aug 31 23:26)
- Claude export artifacts at ~/data/claude-export/: conversations-000.zip, light_metadata-000.zip, projects-000.zip, raw/
- Downloads contain /Users/davec/Downloads/conversations.json, light_metadata-000, projects
- OKF bundles located at /Users/davec/data/kilo-okf and /Users/davec/data/hermes-okf/
- hermes-okf contains 20+ dated .tar.gz archives from 2026-07-22 to 2026-08-23
- Agent memory binary event files under /Users/davec/data/agentmemory/ and /Users/davec/data/state_store.db
- AM health check on localhost:3100 failed (no service running, HTTP 000)
- No adapters/indexers named claude_to_okf or index_okf found via mdfind

## Concepts
- hermes-okf
- claude export
- OKF bundles
- agent memory
- session consolidation plan
- health check

## Files
- `~/.hermes/plans/session-consolidation-plan.md`
- `~/data/claude-export/`
- `/Users/davec/data/hermes-okf/`
- `/Users/davec/data/kilo-okf`
- `/Users/davec/data/agentmemory/`

_Importance: 4 · Confidence: 1_
