---
type: CommandRun
title: Searched FREEFALL_SIGN_ID references and listed docs directory
description: Project at /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxi3zwn_c377a2609d31
tags: ["code signing", "macOS notarization", "DMG build process", "FREEFALL_SIGN_ID environment variable", "commandrun"]
timestamp: 2026-12-21T16:40:30.599600+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Investigated where FREEFALL_SIGN_ID is referenced across the freefall project. The variable appears only in scripts/build_dmg.sh, where it governs macOS Developer ID code signing and DMG notarization. Also listed the docs directory structure, revealing static site assets including install.sh and various comparison pages.

## Facts
- Ran grep for FREEFALL_SIGN_ID in .md, .sh, and Makefile files excluding app/scripts/bundle.sh
- Found matches only in scripts/build_dmg.sh at lines 13, 17, 18, and 64
- FREEFALL_SIGN_ID controls Developer ID signing and notarization of the app and DMG
- Without FREEFALL_SIGN_ID, signing is ad-hoc and notarization is skipped
- docs directory contains HTML pages, install.sh, llms.txt, sitemap.xml, robots.txt, and comparison pages
- Command completed in 667ms with exit code 0 and no errors

## Concepts
- code signing
- macOS notarization
- DMG build process
- FREEFALL_SIGN_ID environment variable

## Files
- `/Users/davec/Work/freefall/scripts/build_dmg.sh`
- `/Users/davec/Work/freefall/docs/`

_Importance: 5 · Confidence: 1_
