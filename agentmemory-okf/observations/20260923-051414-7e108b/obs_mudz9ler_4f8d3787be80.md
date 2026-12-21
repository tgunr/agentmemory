---
type: CommandRun
title: Recent kilo-related files discovered across user directories
description: Search for files matching "*kilo*" modified since 2026-09-20
resource: agentmemory://observation/obs_mudz9ler_4f8d3787be80
tags: ["kilo", "kilocode VSCode extension", "SQLite database", "markdown bundle files", "commandrun"]
timestamp: 2026-09-23T10:46:14.689427+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

A terminal find command searched common application support directories and the home folder for files with "kilo" in the name modified recently. Results indicate an installed kilocode VS Code extension (version 7.7.6), a kilo SQLite database with WAL/shm sidecars, a kilo state directory, a pre-kilo-fix settings backup, and numerous kilo__ markdown bundle files, suggesting active use or migration involving a tool called kilo.

## Facts
- VS Code cached extension: kilocode.kilo-code-7.7.6-darwin-arm64 in ~/Library/Application Support/Code/CachedExtensionVSIXs/
- SQLite database files kilo.db, kilo.db-wal, kilo.db-shm exist at ~/.local/share/kilo/
- State directory exists at ~/.local/state/kilo
- File ~/.openwarp/settings.toml.pre-kilo-fix suggests a kilo-related migration or fix
- Multiple kilo__ prefixed markdown bundle files exist in ~/data/consolidated-okf/bundle/

## Concepts
- kilo
- kilocode VSCode extension
- SQLite database
- markdown bundle files

## Files
- `/Users/davec/Library/Application Support/Code/CachedExtensionVSIXs/kilocode.kilo-code-7.7.6-darwin-arm64`
- `/Users/davec/.local/share/kilo/kilo.db`
- `/Users/davec/.local/share/kilo/kilo.db-wal`
- `/Users/davec/.local/share/kilo/kilo.db-shm`
- `/Users/davec/.local/state/kilo`
- `/Users/davec/.openwarp/settings.toml.pre-kilo-fix`
- `/Users/davec/data/consolidated-okf/bundle/`

_Importance: 4 · Confidence: 1_
