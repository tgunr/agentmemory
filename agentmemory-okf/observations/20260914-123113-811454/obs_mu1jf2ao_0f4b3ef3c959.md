---
type: file_write
title: SQLite WAL holder verification script created
description: Diagnostic script for Hermes gateway state database
resource: agentmemory://observation/obs_mu1jf2ao_0f4b3ef3c959
tags: ["SQLite WAL", "Bash scripting", "lsof", "PRAGMA integrity_check", "file_write"]
timestamp: 2026-09-14T17:49:21.883491+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

A diagnostic bash script was written to verify SQLite WAL file holders and database integrity for the Hermes gateway state database. It inspects file existence, directory entries, lsof holders for WAL/SHM files, and runs PRAGMA checks through an embedded Python snippet. The script supports a configurable database path and reports checkpoint status, journal mode, page size, and autocheckpoint settings.

## Facts
- Script written to /Users/davec/.hermes/skills/configuration/hermes-gateway-control/scripts/verify_sqlite_wal_holders.sh
- 1028 bytes written; parent directories were created
- Lint check skipped: no linter available for .sh files
- Script accepts optional DB path argument, defaulting to $HOME/.hermes/state.db
- Checks DB existence, file metadata, directory entries, lsof +L1 WAL holders, and SQLite PRAGMA integrity/journal mode/checkpoint via Python
- Uses sudo lsof +L1 to detect deleted WAL file holders

## Concepts
- SQLite WAL
- Bash scripting
- lsof
- PRAGMA integrity_check

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-gateway-control/scripts/verify_sqlite_wal_holders.sh`

_Importance: 5 · Confidence: 1_
