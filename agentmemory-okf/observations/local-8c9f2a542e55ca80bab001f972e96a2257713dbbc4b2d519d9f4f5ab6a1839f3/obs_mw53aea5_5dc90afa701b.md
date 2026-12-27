---
type: CommandRun
title: SSH query of Duplicati SQLite database on remote host
description: Ran .tables and Backup table SELECT via SSH on 192.168.88.128
resource: agentmemory://observation/obs_mw53aea5_5dc90afa701b
tags: ["SSH remote execution", "SQLite database", "Duplicati backup", "commandrun"]
timestamp: 2026-11-06T14:48:19.657773+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

An SSH command was executed to inspect the Duplicati backup server database on a remote host at 192.168.88.128. The .tables command succeeded and listed 12 tables, but the subsequent SELECT query on the Backup table returned no results and exited with code 1, possibly indicating an empty table or query error.

## Facts
- Connected via SSH BatchMode to davec@192.168.88.128
- Database path: ~/.config/Duplicati/Duplicati-server.sqlite
- .tables succeeded, listing: Backup, Filter, Metadata, Option, Source, UIStorage, ErrorLog, Log, Notification, Schedule, TempFile, Version
- SELECT ID, Name, LastBackupDate, IsTemporary FROM Backup returned no output
- Exit code was 1, indicating the Backup query failed or produced no results
- ED25519 host key for 192.168.88.128 was permanently added to known_hosts

## Concepts
- SSH remote execution
- SQLite database
- Duplicati backup

## Files
- `~/.config/Duplicati/Duplicati-server.sqlite`

_Importance: 4 · Confidence: 1_
