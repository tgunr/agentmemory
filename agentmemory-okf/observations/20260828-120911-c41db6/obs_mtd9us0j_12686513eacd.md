---
type: CommandRun
title: Verified Hermes.app symlink and Gateway string in asar
description: Diagnostic comparing the installed macOS app with the release build
resource: agentmemory://observation/obs_mtd9us0j_12686513eacd
tags: ["macOS app bundle", "symlink resolution", "binary inode comparison", "asar extraction", "Gateway string", "commandrun"]
timestamp: 2026-08-28T18:15:10.672369+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

The diagnostic showed that /Applications/Hermes.app resolves to the release build and both app binaries share the same inode. Extracting and grepping both app.asar archives found the same connections-CsCHCY-W.js asset containing "Gateway:", indicating the string is present in the currently linked application.

## Facts
- /Applications/Hermes.app is a symlink to /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Both /Applications/Hermes.app/Contents/MacOS/Hermes and the release binary have inode 697588867, size 33968 bytes, and timestamp Aug 28 13:03
- The /Applications app.asar extraction to /tmp/asc produced /tmp/asc/dist/assets/connections-CsCHCY-W.js containing "Gateway:"
- The release app.asar extraction to /tmp/asr produced /tmp/asr/dist/assets/connections-CsCHCY-W.js containing "Gateway:"
- The command exited with code 0

## Concepts
- macOS app bundle
- symlink resolution
- binary inode comparison
- asar extraction
- Gateway string

## Files
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Applications/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/tmp/asc/dist/assets/connections-CsCHCY-W.js`
- `/tmp/asr/dist/assets/connections-CsCHCY-W.js`

_Importance: 2 · Confidence: 1_
