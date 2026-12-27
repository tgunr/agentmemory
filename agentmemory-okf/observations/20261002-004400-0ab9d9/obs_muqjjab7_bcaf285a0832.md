---
type: discovery
title: Hermes kanban directory structure discovered
description: Terminal listing of ~/.hermes/kanban/boards/ revealed a "default" board directory
resource: agentmemory://observation/obs_muqjjab7_bcaf285a0832
tags: ["Hermes kanban board directory structure", "ファイルシステム探索", "discovery"]
timestamp: 2026-10-02T05:46:53.297362+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

A terminal command listed the Hermes kanban boards directory and searched for database files. The output shows only a "default" board subdirectory exists, with no database files present, suggesting a fresh or minimal Hermes kanban installation.

## Facts
- Directory ~/.hermes/kanban/boards/ exists and contains a "default" subdirectory
- No .db files were found under ~/.hermes/kanban/ (find returned empty)
- The boards directory is owned by user davec, group staff, created Sep 28 09:56

## Concepts
- Hermes kanban board directory structure
- ファイルシステム探索

## Files
- `~/.hermes/kanban/boards/`
- `~/.hermes/kanban/boards/default`

_Importance: 3 · Confidence: 1_
