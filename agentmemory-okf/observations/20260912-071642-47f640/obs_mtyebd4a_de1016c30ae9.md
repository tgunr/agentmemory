---
type: discovery
title: Scanned .ldb files for hermes.desktop keys
description: execute_code post_tool_call hook
resource: agentmemory://observation/obs_mtyebd4a_de1016c30ae9
tags: ["LevelDB", "hermes.desktop", "VS Code state persistence", "discovery"]
timestamp: 2026-09-12T13:03:12.673698+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Python code used regex to extract hermes.desktop-prefixed keys from LevelDB snapshot files, revealing VS Code desktop state persistence entries such as session tiling, workspace ordering, preview tabs, and turn journals across four .ldb files.

## Facts
- Scanned /tmp/hermes-ls-snapshot/*.ldb block-compressed LevelDB files for hermes.desktop.* keys
- Found keys across 012640.ldb, 018929.ldb, 018931.ldb, 018933.ldb
- Keys include sessionTiles.v2, workspace-cwd, workspaceOrder, previewTabs.v2, inflightTurnJournal.v2, agentsGroupedByWorkspace, panesFlipped, lastPro, sessionSeenCounts, unreadFinishedSessions
- Execution took 13.0 seconds, captured 532 bytes of stdout

## Concepts
- LevelDB
- hermes.desktop
- VS Code state persistence

## Files
- `/tmp/hermes-ls-snapshot/012640.ldb`
- `/tmp/hermes-ls-snapshot/018929.ldb`
- `/tmp/hermes-ls-snapshot/018931.ldb`
- `/tmp/hermes-ls-snapshot/018933.ldb`

_Importance: 5 · Confidence: 1_
