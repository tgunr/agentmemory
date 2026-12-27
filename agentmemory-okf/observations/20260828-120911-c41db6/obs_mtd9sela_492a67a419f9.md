---
type: CommandRun
title: Hermes app.asar inode/mtime and Gateway string check
description: Diagnosed installed vs release asar paths and extracted the installed bundle for a Gateway: search
resource: agentmemory://observation/obs_mtd9sela_492a67a419f9
tags: ["asar extraction", "Electron app bundle inspection", "file metadata comparison", "string search in JS assets", "commandrun"]
timestamp: 2026-08-28T18:13:19.964384+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The command checked the installed Hermes app.asar, compared it with a missing release path, and extracted the installed bundle to /tmp/asarca. It found the installed asar inode, size, and mtime, while the release path was absent. A grep for Gateway: matched connections-CsCHCY-W.js, helping confirm the installed bundle contains that string.

## Facts
- /Applications/Hermes.app/Contents/Resources/app.asar exists with inode 697589405, mode -rw-r--r--, owner davec staff, size 8824431, and mtime 2026-08-28 13:03:45.
- release/mac-arm64/Hermes.app/Contents/Resources/app.asar does not exist; ls and stat both reported No such file or directory.
- The installed asar was extracted to /tmp/asarca with npx asar extract.
- grep -rao "Gateway:" over /tmp/asarca/dist/assets/*.js returned /tmp/asarca/dist/assets/connections-CsCHCY-W.js:Gateway: as the first match, with command exit code 0.
- The command was flagged for delete in root path and auto-approved by smart approval.

## Concepts
- asar extraction
- Electron app bundle inspection
- file metadata comparison
- string search in JS assets

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/tmp/asarca`
- `/tmp/asarca/dist/assets/connections-CsCHCY-W.js`
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 4 · Confidence: 1_
