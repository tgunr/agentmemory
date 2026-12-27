---
type: CommandRun
title: Inspected Hermes LevelDB local storage for turn journal data
description: Searched newest LevelDB file for transcript/inflight turn journal entries
resource: agentmemory://observation/obs_mtye22fc_bb82c3b92583
tags: ["LevelDB local storage", "inflightTurnJournal", "Hermes app data", "ターンジャーナル", "commandrun"]
timestamp: 2026-09-12T12:55:58.915872+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command listed Hermes' LevelDB storage directory and grepped the newest file (018866.ldb) for turn journal and transcript markers. The binary LevelDB file contained embedded readable strings revealing an inflightTurnJournal.v2 key with multiple timestamped turn entries, along with provider, model, and UI configuration data. This indicates the Hermes app persists turn journal state in LevelDB, useful for reconstructing conversation history or debugging turn state.

## Facts
- Command ran in ~/Library/Application Support/Hermes/"Local Storage"/leveldb
- Newest LevelDB file identified: 018866.ldb
- grep searched for transcript-tail, inflightTurnJournal, 20260912_071642, 20260911_132154
- Output contained binary LevelDB data with embedded strings including inflightTurnJournal.v2
- Embedded turn journal entries visible with timestamped IDs (e.g., 26_074003_574fea, 07_061554_5624c3)
- Provider names found: openrouter, llamacpp, anthropic, gemini, ai-api
- Model name found: Qwen3.5-0.8B-BF16; UI settings like theme-v2, agentsGroupedByWorkspace also present

## Concepts
- LevelDB local storage
- inflightTurnJournal
- Hermes app data
- ターンジャーナル

## Files
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb/018866.ldb`

_Importance: 5 · Confidence: 1_
