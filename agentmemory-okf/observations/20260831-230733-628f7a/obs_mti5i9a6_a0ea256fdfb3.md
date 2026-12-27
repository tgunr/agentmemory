---
type: CommandRun
title: Inspected Claude Application Support directory structure
description: Terminal command listing local Claude storage, cookies, and config files
resource: agentmemory://observation/obs_mti5i9a6_a0ea256fdfb3
tags: ["Claude Desktop local storage", "Application Support directory", "cookies database", "LevelDB", "commandrun"]
timestamp: 2026-09-01T04:12:18.935186+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to explore the Claude desktop application's local storage on macOS. The output reveals the Application Support directory layout, including configuration files with multiple backups, a SQLite cookies database, and LevelDB-based local storage. This matters for understanding where Claude persists session data, cookies, and user configuration locally.

## Facts
- Command ran: ls ~/Library/Application Support/Claude/ with cookies and local storage checks
- Directory contents include: ant-did, blob_storage, Cache, Claude Extensions, Claude Extensions Settings, claude-code
- Config files found: claude_desktop_config.json plus .backup, .bak, and .test_backup variants
- Cookies database exists at Cookies (32768 bytes) with empty Cookies-journal
- Local Storage directory contains leveldb subdirectory
- Exit code 0, no errors

## Concepts
- Claude Desktop local storage
- Application Support directory
- cookies database
- LevelDB

## Files
- `~/Library/Application Support/Claude/`
- `~/Library/Application Support/Claude/claude_desktop_config.json`
- `~/Library/Application Support/Claude/Cookies`
- `~/Library/Application Support/Claude/Local Storage/leveldb`

_Importance: 4 · Confidence: 1_
