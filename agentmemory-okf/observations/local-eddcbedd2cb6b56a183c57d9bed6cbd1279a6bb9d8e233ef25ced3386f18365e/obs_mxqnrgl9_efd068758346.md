---
type: CommandRun
title: Inspect Asterisk Database Schema and Files
description: Remote SSH execution to probe MySQL tables and sound files
resource: agentmemory://observation/obs_mxqnrgl9_efd068758346
tags: ["Asterisk PBX", "MySQL schema inspection", "IVR configuration", "Call routing", "timeconditions", "commandrun"]
timestamp: 2026-12-16T21:44:20.157928+00:00
source: agentmemory
session_id: local-eddcbedd2cb6b56a183c57d9bed6cbd1279a6bb9d8e233ef25ced3386f18365e
importance: 5
confidence: 1
---
# Summary

The user executed a remote command via SSH to inspect the schema of several key Asterisk telephony tables and search for 'ctc' related sound files. This provides a baseline understanding of how call routing, IVR details, and time conditions are structured in the system database.

## Facts
- Target host: 192.168.88.230
- Database 'asterisk' contains tables: timeconditions, announcement, ivr_details, and incoming
- timeconditions table includes fields for displayname, truegoto, falsegoto, and timezone
- announcement table links to recording_id
- ivr_details table contains complex timeout and retry logic configuration
- incoming table manages CID, extensions, and destinations

## Concepts
- Asterisk PBX
- MySQL schema inspection
- IVR configuration
- Call routing
- timeconditions

## Files
- `/var/lib/asterisk/sounds`
- `/tftpboot`

_Importance: 5 · Confidence: 1_
