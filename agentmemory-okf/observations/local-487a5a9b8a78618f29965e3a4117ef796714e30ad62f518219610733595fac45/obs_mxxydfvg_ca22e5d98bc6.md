---
type: CommandRun
title: Filesystem search for OKF backups and kanban plugin data
description: Terminal exploration on /Users/davec locating OKF archives and related plugin/state directories
resource: agentmemory://observation/obs_mxxydfvg_ca22e5d98bc6
tags: ["OKF backups", "hermes-okf tar.gz archives", "kanban-empowered plugin", "agent memory state_store.db", "filesystem find/ls search", "commandrun"]
timestamp: 2026-12-22T00:15:45.052221+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A terminal search was run to locate OKF-related data and plugin directories on the local machine. It confirmed the presence of a kanban-empowered plugin and multiple dated hermes-okf backup archives, plus an agent memory state store, indicating prior backup/versioning work on OKF data.

## Facts
- Command checked for ~/.hermes/plugin-data/kanban-empowered, found it at /Users/davec/.hermes/plugin-data/kanban-empowered
- Found /Users/davec/data/kilo-okf directory
- Found /Users/davec/data/hermes-okf directory containing tar.gz backups dated: 20261005, 20261009, 20261017, 20261105, 20261109, 20261117, 20261121 (hermes-okf-YYYYMMDD.tar.gz)
- Found state_store.db directory containing file mem%3Aobs%3Aevt_eb26e1e8d002OV0n5D2VIiOKFz.bin (URL-encoded mem:obs:evt_... identifier)
- Command exited 0 with no errors; timed out at 30s but completed in 1752ms

## Concepts
- OKF backups
- hermes-okf tar.gz archives
- kanban-empowered plugin
- agent memory state_store.db
- filesystem find/ls search

## Files
- `/Users/davec/.hermes/plugin-data/kanban-empowered`
- `/Users/davec/data/kilo-okf`
- `/Users/davec/data/hermes-okf`
- `/Users/davec/data/hermes-okf/hermes-okf-20261005.tar.gz`
- `/Users/davec/data/hermes-okf/hermes-okf-20261009.tar.gz`
- `/Users/davec/data/hermes-okf/hermes-okf-20261017.tar.gz`
- `/Users/davec/data/hermes-okf/hermes-okf-20261105.tar.gz`
- `/Users/davec/data/hermes-okf/hermes-okf-20261109.tar.gz`
- `/Users/davec/data/hermes-okf/hermes-okf-20261117.tar.gz`
- `/Users/davec/data/hermes-okf/hermes-okf-20261121.tar.gz`
- `/Users/davec/data/state_store.db/mem%3Aobs%3Aevt_eb26e1e8d002OV0n5D2VIiOKFz.bin`

_Importance: 3 · Confidence: 1_
