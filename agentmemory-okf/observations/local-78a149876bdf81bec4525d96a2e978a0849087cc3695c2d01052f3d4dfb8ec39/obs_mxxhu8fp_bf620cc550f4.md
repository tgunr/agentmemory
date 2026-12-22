---
type: CommandRun
title: Verified code signing identity of Freefall.app builds
description: Compared build and /Applications copies of Freefall.app
resource: agentmemory://observation/obs_mxxhu8fp_bf620cc550f4
tags: ["macOS code signing", "codesign identity verification", "commandrun"]
timestamp: 2026-12-21T16:32:55.093218+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Ran codesign to verify that the locally built Freefall.app and the installed /Applications copy have identical code signing identity. Both apps are signed as ai.freefall.app with the same certificate leaf, confirming the build matches the installed release signing identity.

## Facts
- Command ran codesign -d -r- on both /Users/davec/Work/freefall/app/build/Freefall.app and /Applications/Freefall.app
- Both executables signed with identifier "ai.freefall.app"
- Both copies share certificate leaf hash H"343e353f3032d30b9eab3fcd7dc69985253b88fe"
- Exit code 0; no errors
- Working directory: /Users/davec/Work/freefall

## Concepts
- macOS code signing
- codesign identity verification

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app`
- `/Applications/Freefall.app`

_Importance: 5 · Confidence: 1_
