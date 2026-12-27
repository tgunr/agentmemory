---
type: CommandRun
title: SSH check for Duplicati process and config on remote macOS host
description: Connected to davec@192.168.88.128 via SSH
resource: agentmemory://observation/obs_mw53aahb_8458740ddeef
tags: ["SSH remote execution", "Duplicati backup software", "macOS Application Support directory", "Duplicati-server.sqlite database", "commandrun"]
timestamp: 2026-11-06T14:48:14.731464+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

Ran an SSH command against a remote macOS host to determine whether Duplicati was running and where its configuration lives. No Duplicati process was active, but configuration and database files were discovered under the user's .config and Library Application Support directories, indicating Duplicati is installed but not currently executing.

## Facts
- Host key 192.168.88.128 (ED25519) added to known hosts
- No Duplicati process found running on the remote host
- Duplicati config found at /Users/davec/.config/Duplicati
- Duplicati-server.sqlite located at /Users/davec/.config/Duplicati/Duplicati-server.sqlite
- Additional Duplicati support data at /Users/davec/Library/Application Support/Duplicati
- SSH command exited with code 0 and no errors

## Concepts
- SSH remote execution
- Duplicati backup software
- macOS Application Support directory
- Duplicati-server.sqlite database

## Files
- `/Users/davec/.config/Duplicati`
- `/Users/davec/.config/Duplicati/Duplicati-server.sqlite`
- `/Users/davec/Library/Application Support/Duplicati`

_Importance: 5 · Confidence: 1_
