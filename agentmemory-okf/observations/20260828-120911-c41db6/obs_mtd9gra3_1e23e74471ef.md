---
type: CommandRun
title: Vite build passed but macOS dist failed; Gateway label verified in asar
description: Post-build verification in the Hermes desktop app directory
resource: agentmemory://observation/obs_mtd9gra3_1e23e74471ef
tags: ["Vite build", "Electron macOS packaging", "asar extraction", "macOS arm64", "Gateway label", "commandrun"]
timestamp: 2026-08-28T18:04:16.537825+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The verification rebuilt the desktop app and attempted macOS packaging; the Vite build succeeded but dist:mac failed. The Gateway label was still found in the extracted app.asar bundle, so label presence was confirmed despite the packaging error.

## Facts
- Ran npm run build in /Users/davec/.hermes/hermes-agent/apps/desktop; it exited 0 and the build log reported assert-dist-built: dist/index.html + assets present.
- npm run dist:mac exited 1; npm error showed the failing command was sh -c npm run build and npm run builder -- --mac.
- Extracted release/mac-arm64/Hermes.app/Contents/Resources/app.asar to /tmp/asarfin2 with stderr suppressed.
- grep found Gateway: in /tmp/asarfin2/dist/assets/connections-CsCHCY-W.js and printed Gateway label present.

## Concepts
- Vite build
- Electron macOS packaging
- asar extraction
- macOS arm64
- Gateway label

## Files
- `/tmp/hb-final2-build.log`
- `/tmp/hb-final2-dist.log`
- `/tmp/asarfin2/dist/assets/connections-CsCHCY-W.js`
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 4 · Confidence: 1_
