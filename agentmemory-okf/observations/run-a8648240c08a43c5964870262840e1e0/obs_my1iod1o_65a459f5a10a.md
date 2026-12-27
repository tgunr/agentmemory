---
type: CommandRun
title: Queried macOS TCC.db for Music/Bluetooth clients
description: SSH command to mini.local inspected system and user TCC accessibility databases
resource: agentmemory://observation/obs_my1iod1o_65a459f5a10a
tags: ["macOS TCC privacy permissions", "SQLite database query", "SSH remote command", "commandrun"]
timestamp: 2026-12-24T12:07:25.452212+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A diagnostic command queried macOS privacy/permission records on mini.local for clients related to Music and Bluetooth. The system TCC database returned two SystemPolicyAllFiles entries for pgmusic components, while the user TCC database could not be opened, indicating a missing or inaccessible user database.

## Facts
- Ran an SSH command to mini.local using sudo -n sqlite3 against the system TCC.db and a user TCC.db query filtering clients containing Music or bluetooth; command exit code was 0.
- System TCC.db returned rows: kTCCServiceSystemPolicyAllFiles | com.pgmusic.installManager | 2 | 4 and kTCCServiceSystemPolicyAllFiles | com.pgmusic.Band-in-a-Box | 0 | 5.
- User TCC.db query failed with: unable to open database "/Users/davec/Library/Application Support/com.apple.TCC/TCC.db": unable to open database file.

## Concepts
- macOS TCC privacy permissions
- SQLite database query
- SSH remote command

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 4 · Confidence: 1_
