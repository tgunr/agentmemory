---
type: discovery
title: Raw LevelDB bytes reveal sessionTiles.v2 JSON payload in 018929.ldb
description: Chromium LevelDB file contains the key and JSON value with binary framing
resource: agentmemory://observation/obs_mtyenb28_d03675824ed3
tags: ["Chromium LevelDB", "sessionTiles", "LevelDB binary format", "local storage extraction", "discovery"]
timestamp: 2026-09-12T13:12:29.884969+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 6
confidence: 1
---
# Summary

The raw bytes of 018929.ldb contain the sessionTiles.v2 entry at offset 72692. The key "hermes.desktop.sessionTiles.v2" is stored with a "file://" prefix, and the value is a JSON object containing "develop" and "systems" arrays with tile metadata (anchor, dir, storedPxId, mode). This confirms the data lives in the .ldb file but is wrapped in Chromium LevelDB's binary record format, explaining why naive text extraction missed it.

## Facts
- File: /tmp/hermes-ls-snapshot/018929.ldb, search term 'hermes.desktop.sessionTiles' found at byte offset 72692
- Key is "hermes.desktop.sessionTiles.v2" prefixed with "file://" scheme in the LevelDB record
- Value is JSON: {"develop":[{"anchor":"workspace","dir":"center","storedPxId":"20260807_123358_e10255",...}],"systems":[...]}
- JSON contains "develop" array of objects with anchor, dir, storedPxId, mode fields and "systems" array
- Binary framing present around key/value; structure is Chromium LevelDB with compression/encoding

## Concepts
- Chromium LevelDB
- sessionTiles
- LevelDB binary format
- local storage extraction

## Files
- `/tmp/hermes-ls-snapshot/018929.ldb`

_Importance: 6 · Confidence: 1_
