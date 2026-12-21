---
type: CommandRun
title: Downloaded old Hermes electron-main bundle and grepped profile commands
description: Fetched app.asar.unpacked electron-main.mjs from pro.local to inspect legacy profile CLI handling
resource: agentmemory://observation/obs_mvuh8pbd_5deee2278515
tags: ["Electron main process", "Hermes agent CLI", "profile management", "app.asar.unpacked", "scp remote file transfer", "commandrun"]
timestamp: 2026-10-30T04:33:27.333233+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

Transferred and searched a legacy Hermes desktop main-process bundle to locate profile-listing CLI logic. The old bundle contains no "profile list" string and only one "profiles.list" reference, indicating profile listing is handled elsewhere or differently in this build.

## Facts
- SCP copied /tmp/old-electron-main.mjs from pro.local:~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-main.mjs
- File size is 3,020,064 bytes (3.0 MB)
- grep for "profile list" (with quotes/backticks allowed) returned no matches
- Count of "profiles.list" occurrences: 1
- Count of "--json" occurrences: 4
- Command exited with code 0 and no error output

## Concepts
- Electron main process
- Hermes agent CLI
- profile management
- app.asar.unpacked
- scp remote file transfer

## Files
- `/tmp/old-electron-main.mjs`

_Importance: 5 · Confidence: 1_
