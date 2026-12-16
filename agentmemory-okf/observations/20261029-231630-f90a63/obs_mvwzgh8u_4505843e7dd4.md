---
type: CommandRun
title: Inspect Hermes Local Storage LevelDB
description: Remote inspection of application state via SSH
resource: agentmemory://observation/obs_mvwzgh8u_4505843e7dd4
tags: ["LevelDB", "Local Storage", "Remote Inspection", "Shell Regex Syntax", "commandrun"]
timestamp: 2026-10-31T22:38:55.558984+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

An attempt was made to remotely inspect the Hermes application's LevelDB storage to extract specific configuration scopes. The command failed to retrieve data because the complex grep regex caused shell syntax errors in zsh.

## Facts
- Target directory: ~/Library/Application Support/Hermes/Local Storage/leveldb
- Files found: 000005.ldb, 012656.ldb, 012657.log, 012658.ldb, CURRENT
- Attempted to grep specific keys: profile-scope, sidebar-scope, workspace-cwd, lastConnection
- The grep command failed due to zsh shell parsing errors with the regex pattern

## Concepts
- LevelDB
- Local Storage
- Remote Inspection
- Shell Regex Syntax

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb`

_Importance: 4 · Confidence: 1_
