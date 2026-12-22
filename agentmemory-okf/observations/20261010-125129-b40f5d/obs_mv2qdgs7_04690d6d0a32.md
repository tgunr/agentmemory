---
type: CommandRun
title: Deployed Hermes desktop build assets to mac-arm64
description: Copies built frontend assets into app.asar.unpacked and verifies marker strings.
resource: agentmemory://observation/obs_mv2qdgs7_04690d6d0a32
tags: ["desktop app deployment", "asar unpacked resources", "hashed asset filenames", "i18n bundle", "commandrun"]
timestamp: 2026-10-10T18:31:33.172579+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

The command deployed freshly built desktop frontend assets into the macOS arm64 Hermes app bundle by copying files into the unpacked resources directory. Marker checks confirmed the deployed JavaScript bundles contain the expected session-context UI code and that the HTML references the same hashed asset names.

## Facts
- Copied dist/assets/index-D8LKecIp.js and dist/assets/i18n-6BHTp9SH.js into release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/.
- Copied dist/index.html into release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/index.html.
- Verification grep found both index-D8LKecIp.js and i18n-6BHTp9SH.js contain session-context-rail or toggleSessionContext markers.
- index.html references index-D8LKecIp.js and i18n-6BHTp9SH.js; command exit code was 0.

## Concepts
- desktop app deployment
- asar unpacked resources
- hashed asset filenames
- i18n bundle

## Files
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/index-D8LKecIp.js`
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/i18n-6BHTp9SH.js`
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/index.html`

_Importance: 5 · Confidence: 1_
