---
type: CommandRun
title: Failed attempt to query macOS TCC.db for freefall entries
description: Terminal command to inspect TCC access database returned unable to open database file
resource: agentmemory://observation/obs_mxvzssiu_165ffb1c57d0
tags: ["macOS TCC database", "System Integrity Protection (SIP)", "Transparency Consent and Control", "commandrun"]
timestamp: 2026-12-20T15:20:08.550121+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

The agent attempted to read the macOS TCC (Transparency, Consent, and Control) database to find access entries related to "freefall", but the query failed because the TCC.db file at /Users/davec/Library/Application Support/com.apple.TCC/TCC.db could not be opened. This is expected behavior on modern macOS where SIP restricts direct access to the TCC database.

## Facts
- Command queried /Users/davec/Library/Application Support/com.apple.TCC/TCC.db for rows where client or indirect_object_identifier contains 'freefall'
- Error: unable to open database file, likely due to macOS System Integrity Protection (SIP) or TCC.db permissions
- Command duration was 396ms, tool status ok, exit_code 0
- SQL selected service, client, client_type, auth_value, last_modified, indirect_object_identifier from access table

## Concepts
- macOS TCC database
- System Integrity Protection (SIP)
- Transparency Consent and Control

## Files
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 3 · Confidence: 1_
