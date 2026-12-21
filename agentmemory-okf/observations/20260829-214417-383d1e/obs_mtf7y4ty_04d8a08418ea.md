---
type: Search
title: Locate Hermes desktop command definitions and verify asar packaging
description: Search of apps/desktop found only bundled minified assets; released app.asar exists
resource: agentmemory://observation/obs_mtf7y4ty_04d8a08418ea
tags: ["Electron desktop app", "asar archive", "command catalog", "slash commands", "quick commands", "autocomplete", "Hermes desktop", "minified JavaScript bundles", "search"]
timestamp: 2026-08-30T02:57:20.370874+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

The agent investigated where the Hermes desktop app defines slash commands, quick commands, and autocomplete behavior. The search found only compiled minified bundles in dist/assets, while confirming the packaged macOS app contains an app.asar archive, indicating the released build ships compiled code rather than readable source.

## Facts
- grep for commands.catalog, slashCommand, quick_commands, and autocomplete in hermes-agent/apps/desktop matched only dist/assets JavaScript bundles such as protobuf-D1ij_kNL.js, mllike-B45xgp2S.js, mbox-BEMVcqjs.js, index-BJTmAFR6.js, dist-BQt7K144.js, and several other hashed assets.
- No matches were reported from non-dist source files under hermes-agent/apps/desktop, so command-catalog logic is not visible in the searched source tree.
- hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar exists and is 8,824,431 bytes, modified Aug 28 13:17.
- Command exited with code 0.

## Concepts
- Electron desktop app
- asar archive
- command catalog
- slash commands
- quick commands
- autocomplete
- Hermes desktop
- minified JavaScript bundles

## Files
- `hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `hermes-agent/apps/desktop/dist/assets/index-BJTmAFR6.js`
- `hermes-agent/apps/desktop/dist/assets/dist-BQt7K144.js`

_Importance: 4 · Confidence: 1_
