---
type: CommandRun
title: Inspect Asterisk MySQL Schema via SSH
description: Remote database inspection for timegroups, IVR, announcements, and incoming calls
resource: agentmemory://observation/obs_mxqnr5sd_ea9511becb9f
tags: ["Asterisk PBX", "MySQL schema inspection", "Remote database administration", "SQL schema mismatch", "commandrun"]
timestamp: 2026-12-16T21:44:06.157954+00:00
source: agentmemory
session_id: local-eddcbedd2cb6b56a183c57d9bed6cbd1279a6bb9d8e233ef25ced3386f18365e
importance: 6
confidence: 1
---
# Summary

The user executed a batch of MySQL queries over SSH to map the Asterisk database schema. Several queries failed due to missing columns, indicating a schema mismatch between the expected queries and the actual database structure.

## Facts
- Connected to 192.168.88.230 via SSH
- Database 'asterisk' contains tables: timeconditions, timegroups_details, timegroups_groups, ivr_details, ivr_entries, announcement, incoming
- Query error: 'timegroupid' column missing in 'timeconditions' table
- Query error: 'recording' column missing in 'announcement' table
- Query error: 'ivr_id' column missing in 'ivr_details' table
- Query error: 'privacy' column missing in 'incoming' table
- Custom sounds found in /var/lib/asterisk/sounds/custom/

## Concepts
- Asterisk PBX
- MySQL schema inspection
- Remote database administration
- SQL schema mismatch

## Files
- `/var/lib/asterisk/sounds/custom/`

_Importance: 6 · Confidence: 1_
