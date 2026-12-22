---
type: CommandRun
title: Session tile persistence logic in session-states.ts
description: grep and sed reveal persistTiles function and TILES_KEY usage
resource: agentmemory://observation/obs_mtye46cq_98700ba3ffbf
tags: ["session tile persistence", "localStorage writeJson", "Zustand atom", "desktop window management", "commandrun"]
timestamp: 2026-09-12T12:57:37.314724+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Inspected session-states.ts to understand how desktop session tiles are persisted. Tiles are stored under hermes.desktop.sessionTiles.v2 via persistTiles(), which writes the tilesByProfile map to shared origin storage and is skipped for secondary/browser windows. saveTiles() separates session and bot tiles by profile, and profile switches restore the new profile's tiles into $sessionTiles.

## Facts
- TILES_KEY = 'hermes.desktop.sessionTiles.v2' at line 762; LEGACY_TILES_KEY = 'hermes.desktop.sessionTiles.v1' at line 763
- persistTiles() defined at line 893, calls writeJson(TILES_KEY, tilesByProfile) to store all profile tile buckets
- persistTiles() is called at lines 920 and 1859
- Secondary windows and browser pop-outs skip tile persistence entirely (early return in persistTiles, empty initial $sessionTiles)
- saveTiles() splits tiles into sessionTiles and botTiles buckets by workspaceMode and stores them under tilesByProfile[profileKey()] and tilesByProfile[BOTS_TILE_BUCKET]
- Profile switch subscribes to $activeGatewayProfile to restore $sessionTiles from the matching profile bucket plus bots bucket

## Concepts
- session tile persistence
- localStorage writeJson
- Zustand atom
- desktop window management

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session-states.ts`

_Importance: 5 · Confidence: 1_
