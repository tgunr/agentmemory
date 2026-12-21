---
type: CommandRun
title: TCC database access denied with sudo
description: Attempting to query macOS TCC access database for Full Disk Access policy
resource: agentmemory://observation/obs_mug09cte_adb940707636
tags: ["macOS TCC database", "Full Disk Access", "sqlite3", "kTCCServiceSystemPolicyAllFiles", "commandrun"]
timestamp: 2026-09-24T20:49:35.517430+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

The user attempted to read the macOS TCC (Transparency, Consent, and Control) database using sudo sqlite3 to inspect Full Disk Access entries. The operation failed with an authorization denied error, indicating that even elevated privileges via sudo cannot bypass TCC's system integrity protection on this database file.

## Facts
- Command: sudo sqlite3 "/Library/Application Support/com.apple.TCC/TCC.db" "SELECT * FROM access WHERE service='kTCCServiceSystemPolicyAllFiles';"
- Error: unable to open database "/Library/Application Support/com.apple.TCC/TCC.db": authorization denied
- Exit code was 0 despite error output
- Target path: /Library/Application Support/com.apple.TCC/TCC.db
- Service queried: kTCCServiceSystemPolicyAllFiles

## Concepts
- macOS TCC database
- Full Disk Access
- sqlite3
- kTCCServiceSystemPolicyAllFiles

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
