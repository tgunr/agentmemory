---
type: CommandRun
title: Searched Hermes local storage leveldb for desktop keys
description: Ran strings/grep against Hermes LevelDB files to extract persisted key names
resource: agentmemory://observation/obs_mvwri09m_872bd5b15d95
tags: ["LevelDB local storage inspection", "Hermes desktop keys", "strings and grep command", "commandrun"]
timestamp: 2026-10-31T18:56:09.943714+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

Inspected Hermes desktop app's LevelDB local storage files to discover persisted configuration and state keys. The search revealed numerous hermes.desktop.* preference keys covering composer, layout, metrics, sessions, threads, and workspace state, plus a jectScope key. This is read-only reconnaissance of locally stored app data.

## Facts
- Executed Python via hermes_tools.terminal running shell commands against ~/Library/Application Support/Hermes/Local Storage/leveldb/*.log and *.ldb
- Found 31 unique hermes.desktop.* keys including agentsGroupedByWorkspace, alwaysExternalLinks.v, composer.model, composer.provider, layoutTree.v, metrics.v, pro, sessionTiles.v, workspace-cwd, and others
- Found key "jectScope" via case-insensitive grep for jectscope
- Both commands completed with exit_code 0, 2 tool calls, 0.27 seconds duration, 1003 bytes output

## Concepts
- LevelDB local storage inspection
- Hermes desktop keys
- strings and grep command

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/`

_Importance: 4 · Confidence: 1_
