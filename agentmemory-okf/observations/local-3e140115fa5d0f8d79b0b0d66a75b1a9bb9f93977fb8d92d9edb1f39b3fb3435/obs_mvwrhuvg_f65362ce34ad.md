---
type: CommandRun
title: Extracted Hermes UI layout from LevelDB local storage
description: Terminal search of ~/Library/Application Support/Hermes Local Storage/leveldb files
resource: agentmemory://observation/obs_mvwrhuvg_f65362ce34ad
tags: ["LevelDB", "local storage", "UI layout configuration", "terminal string search", "commandrun"]
timestamp: 2026-10-31T18:56:02.952996+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

A terminal command searched Hermes' LevelDB local storage files for UI configuration strings related to project, workspace, and scope. It recovered a split layout definition from 036657.log describing pane group organization and weights for the Hermes workspace interface. The other two LevelDB files contained no matching strings.

## Facts
- Searched 036657.log, 036658.ldb, and 036656.ldb for strings matching project/workspace/scope
- Recovered split layout JSON from 036657.log with row orientation and child pane groups
- Pane groups include sessions, hermes-bots:pane, workspace, review, terminal, preview, hermes-bots:routines, and files
- Layout weights: [2259, 990.635591167127, 1935.25, 3870.5]
- Command completed with exit code 0 in 0.16 seconds

## Concepts
- LevelDB
- local storage
- UI layout configuration
- terminal string search

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/036657.log`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/036658.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/036656.ldb`

_Importance: 4 · Confidence: 1_
