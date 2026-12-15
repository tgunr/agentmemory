---
type: CommandRun
title: Inspect Duplicati SQLite schema and backup list
description: Remote SSH command to query Duplicati database via sqlite3
resource: agentmemory://observation/obs_mw53ahwz_ed7972e06251
tags: ["SQLite schema", "Duplicati", "remote database inspection", "commandrun"]
timestamp: 2026-11-06T14:48:24.367277+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

The command remotely accessed a Duplicati server to inspect the schema and metadata of the 'Backup' table. This was done to understand the structure of the backup configuration stored in the SQLite database.

## Facts
- Target host: 192.168.88.128
- Database path: ~/.config/Duplicati/Duplicati-server.sqlite
- Table 'Backup' schema: ID (INTEGER), Name (TEXT), Description (TEXT), Tags (TEXT), TargetURL (TEXT), DBPath (TEXT)

## Concepts
- SQLite schema
- Duplicati
- remote database inspection

## Files
- `~/.config/Duplicati/Duplicati-server.sqlite`

_Importance: 4 · Confidence: 1_
