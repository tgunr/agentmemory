---
type: CommandRun
title: Queried macOS TCC database and logs for Music app permissions via SSH
description: Remote execution on mini.local to inspect com.apple.Music privacy access records
resource: agentmemory://observation/obs_my1jo3o7_b9b7c758c021
tags: ["macOS TCC privacy permissions", "tccd daemon", "sqlite3 TCC.db access", "unified logging log show predicate", "SSH remote command execution", "com.apple.Music app diagnostics", "commandrun"]
timestamp: 2026-12-24T12:35:12.919115+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

An SSH command to mini.local tried to read the macOS TCC database for Music-related access rows, but the sqlite3 open failed due to file access restrictions, so it pivoted to unified logging for the tccd daemon. The log output confirms com.apple.Music is actively requesting TCC access and that WindowServer is also involved as a requestor, useful for diagnosing Music app privacy permissions.

## Facts
- Command ran over SSH to mini.local and first attempted sqlite3 on TCC.db at /Users/davec/Library/Application Support/com.apple.TCC/TCC.db, which failed with "unable to open database file".
- Fallback used /usr/bin/log show --last 12h with predicate process == "tccd", filtered for com.apple.Music, limited to 30 lines via head.
- Logs show com.apple.Music process pid 34799, auid 501, euid 501, binary /System/Applications/Music.app/Contents/MacOS/Music making TCC access requests handled by tccd daemons pids 182 and 651.
- WindowServer (pid 180, auid 88, euid 88) is shown as a requestor checking access for com.apple.Music.
- Log entries include AUTHREQ_ATTRIBUTION, AUTHREQ_SUBJECT, and -[TCCDAccessIdentity staticCode] lines indicating code signature lookups for com.apple.Music.
- Output was truncated because of the head -20 / head -30 pipeline limits; tool duration was about 10 seconds and status was ok.

## Concepts
- macOS TCC privacy permissions
- tccd daemon
- sqlite3 TCC.db access
- unified logging log show predicate
- SSH remote command execution
- com.apple.Music app diagnostics

## Files
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`
- `/System/Applications/Music.app/Contents/MacOS/Music`

_Importance: 4 · Confidence: 1_
