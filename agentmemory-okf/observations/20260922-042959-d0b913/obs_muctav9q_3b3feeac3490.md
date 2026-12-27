---
type: CommandRun
title: Inspected OpenWarp model pins in SQLite stores
description: Searched local OpenWarp state stores for alternative byop:: model IDs
resource: agentmemory://observation/obs_muctav9q_3b3feeac3490
tags: ["OpenWarp", "model pinning", "byop:: model IDs", "SQLite state store", "binary string extraction", "commandrun"]
timestamp: 2026-09-22T15:11:30.251517+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The command probed OpenWarp local state stores for alternate model pins. It found no kilo-auto references in /Users/davec/.openwarp/data/, but binary strings in warp.sqlite exposed three byop::kilo-auto variants plus a generic byop::model marker.

## Facts
- grep -rl "kilo-auto" /Users/davec/.openwarp/data/ returned no matches.
- /Users/davec/.openwarp/data/state_store.db is a directory containing mem:access.bin, mem:health.bin, mem:index:bm25.bin, mem:sessions.bin, and mem:obs:* demo .bin files, dated May 18.
- A sqlite3 query against /Users/davec/.openwarp/data/state_store.db/* emitted no visible rows.
- strings on /Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite returned byop::kilo-auto/balanced, byop::kilo-auto/free, byop::kilo-auto/small, and byop::model.
- The terminal command completed with exit_code 0.

## Concepts
- OpenWarp
- model pinning
- byop:: model IDs
- SQLite state store
- binary string extraction

## Files
- `/Users/davec/.openwarp/data/state_store.db`
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`

_Importance: 4 · Confidence: 1_
