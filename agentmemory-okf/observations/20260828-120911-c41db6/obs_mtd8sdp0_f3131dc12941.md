---
type: CommandRun
title: Debug strings found in Electron dist build assets
description: Investigation of unpacked build artifacts vs packaged asar in desktop app
resource: agentmemory://observation/obs_mtd8sdp0_f3131dc12941
tags: ["Electron app packaging", "asar archive", "debug strings in production build", "electron-builder", "commandrun"]
timestamp: 2026-08-28T17:45:19.186543+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The command searched an unpacked Electron build for debug placeholder strings and compared asset timestamps against the packaged app.asar. Debug strings were found in dist/assets/index-Dq0w29w2.js, indicating development artifacts may be present in production builds. The asar was created three seconds after the JS asset, consistent with a recent electron-builder run.

## Facts
- Debug strings GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER found in dist/assets/index-Dq0w29w2.js
- dist/assets/index-Dq0w29w2.js modified Aug 28 12:43:21 2026, 2,879,512 bytes
- release/mac-arm64/Hermes.app/Contents/Resources/app.asar modified Aug 28 12:43:24 2026, 8,824,431 bytes
- electron-builder dist logs in /tmp range from hb-b3.log (12:40:26) to hb-d4.log (12:43:54) on Aug 28
- No asar module binary found at node_modules/.bin/asar or node_modules asar.js

## Concepts
- Electron app packaging
- asar archive
- debug strings in production build
- electron-builder

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/index-Dq0w29w2.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
