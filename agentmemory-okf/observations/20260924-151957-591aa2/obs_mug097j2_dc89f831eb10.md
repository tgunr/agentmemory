---
type: CommandRun
title: TCC database access denied
description: Attempted to query macOS TCC.db for SystemPolicyAllFiles access records
resource: agentmemory://observation/obs_mug097j2_dc89f831eb10
tags: ["macOS TCC database", "System Integrity Protection (SIP)", "sqlite3", "TCCServiceSystemPolicyAllFiles", "macOS security authorization", "commandrun"]
timestamp: 2026-09-24T20:49:28.664387+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to query the macOS TCC (Transparency, Consent, and Control) database for SystemPolicyAllFiles access records using sqlite3 with elevated privileges. The operation was denied with an authorization error, likely due to macOS System Integrity Protection (SIP) or TCC protecting its own database, even when run with sudo. This indicates read access to TCC.db is restricted at the system level.

## Facts
- Command attempted to read macOS TCC.db using sqlite3 with sudo privileges
- Target service queried: kTCCServiceSystemPolicyAllFiles
- Received authorization denied error despite using sudo
- Exit code was 0, indicating sqlite3 ran but could not open the database
- Error message: unable to open database "/Library/Application Support/com.apple.TCC/TCC.db": authorization denied

## Concepts
- macOS TCC database
- System Integrity Protection (SIP)
- sqlite3
- TCCServiceSystemPolicyAllFiles
- macOS security authorization

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
