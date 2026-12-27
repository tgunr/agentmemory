---
type: CommandRun
title: Verified Freefall.app code signature and build parity
description: Terminal check of installed app vs build output on macOS
resource: agentmemory://observation/obs_mxxjczw5_1e5af104ad17
tags: ["code signing verification", "LaunchServices registration", "build artifact parity", "macOS app bundle", "commandrun"]
timestamp: 2026-12-21T17:15:30.101122+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Ran a terminal verification confirming the installed Freefall.app is properly code-signed, registered in LaunchServices, and identical to the local build output. This validates that the shipped application matches the built artifact and is not tampered with.

## Facts
- /Applications/Freefall.app code signature verifies OK with deep strict check
- Signed by Developer ID Application: David Carlton (BG856GB4D8), timestamp Dec 21, 2026 at 11:15:06
- LaunchServices registers the app at /Applications/Freefall.app
- Installed copy SHA256 (6eeae3ef...) matches build copy at /Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall
- Makefile removes app/build on make clean

## Concepts
- code signing verification
- LaunchServices registration
- build artifact parity
- macOS app bundle

## Files
- `/Applications/Freefall.app`
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`
- `/Users/davec/Work/freefall/Makefile`

_Importance: 5 · Confidence: 1_
