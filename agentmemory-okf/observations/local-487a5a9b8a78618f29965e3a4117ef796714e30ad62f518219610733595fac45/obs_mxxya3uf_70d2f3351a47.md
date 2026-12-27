---
type: CommandRun
title: Query sessions filtered by Equipment/P3 cwd
description: SQLite lookup in ~/.hermes/state.db
resource: agentmemory://observation/obs_mxxya3uf_70d2f3351a47
tags: ["SQLite session lookup", "Equipment/P3", "xTool X20P3", "commandrun"]
timestamp: 2026-12-22T00:13:09.495220+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

Ran a SQLite query against ~/.hermes/state.db to list recent sessions whose working directory matches Equipment/P3. Two matching sessions were returned, one active (balsa cutting on X20P3) and one archived (xTool Studio focal length measurement).

## Facts
- Command queried sessions table where cwd LIKE '%Equipment/P3%', ordered by started_at desc, limit 20
- Result 1: id local-7af50b71b6623d971cb714eb1cc57c54420ebebda86847b6a0015f7111565eeb, title "Cutting 1.6 mm balsa on X20P3 80 W", started 2026-12-09 17:48:35, archived=0, hidden=0, source=local
- Result 2: id local-5d2e621e09291e5a364da1afc5c4d5097585fc7910b4a2c716b7bc8150d1bc8e, title "View auto-measured focal length in xTool Studio", started 2026-12-05 12:28:28, archived=1, hidden=0, source=local
- Exit code 0, no error

## Concepts
- SQLite session lookup
- Equipment/P3
- xTool X20P3

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
