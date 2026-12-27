---
type: CommandRun
title: Checked Hermes.app version and legacy connection.json on pro.local
description: SSH inspection of pro.local macOS app and stored connection config
resource: agentmemory://observation/obs_mtd4bsjy_65b59c4ee400
tags: ["Hermes app", "SSH remote connection", "legacy config migration", "safeStorage token", "commandrun"]
timestamp: 2026-08-28T15:40:26.825593+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

Ran an SSH command against pro.local to inspect the installed Hermes.app version and the legacy connection.json. The app is at version 0.0.1, and the legacy config points to mini.local over SSH with token auth and an empty profiles map. A safeStorage-encoded token is present in the file and was not reproduced.

## Facts
- Hermes.app on pro.local reports CFBundleShortVersionString 0.0.1 and CFBundleVersion 0.0.1
- Legacy connection.json on pro.local uses mode "ssh" with remote host mini.local, user davec, keyPath ~/.ssh/id_rsa, authMode token
- profiles object in legacy connection.json is empty
- stat of Hermes binary did not return a build date in output
- connection.json contains a safeStorage-encoded token value (redacted)

## Concepts
- Hermes app
- SSH remote connection
- legacy config migration
- safeStorage token

## Files
- `/Applications/Hermes.app/Contents/Info.plist`
- `~/Library/Application Support/Hermes/connection.json`

_Importance: 4 · Confidence: 1_
