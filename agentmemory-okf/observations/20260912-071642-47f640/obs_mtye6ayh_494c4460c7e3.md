---
type: CommandRun
title: Searched Hermes LevelDB for hermes.desktop.lastPro state key
description: Terminal grep in ~/Library/Application Support/Hermes/"Local Storage"/leveldb
resource: agentmemory://observation/obs_mtye6ayh_494c4460c7e3
tags: ["LevelDB", "Hermes desktop application state", "key-value local storage", "commandrun"]
timestamp: 2026-09-12T12:59:16.584386+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A terminal grep was run against Hermes LevelDB storage files to locate the key hermes.desktop.lastPro. The key was found in 018911.ldb alongside binary context containing route/connection metadata and a timestamp, indicating this stores desktop application state such as recent projects or connections.

## Facts
- Command searched *.log and *.ldb files for "hermes.desktop.lastPro" patterns
- Key "hermes.desktop.lastPro" found in 018911.ldb
- Surrounding binary context includes "ByConnection", "Route.p", ".ai", and timestamp "20260829_222045_99a6be+"
- Exit code 0, no errors

## Concepts
- LevelDB
- Hermes desktop application state
- key-value local storage

## Files
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb/018911.ldb`

_Importance: 4 · Confidence: 1_
