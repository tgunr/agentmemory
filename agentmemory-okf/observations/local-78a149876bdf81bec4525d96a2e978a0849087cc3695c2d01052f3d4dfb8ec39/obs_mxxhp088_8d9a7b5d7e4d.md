---
type: CommandRun
title: Checked Freefall.app code signing identity
description: Compared installed and build app signatures on macOS
resource: agentmemory://observation/obs_mxxhp088_8d9a7b5d7e4d
tags: ["macOS code signing", "codesign -dv", "application bundle identifier", "TeamIdentifier", "commandrun"]
timestamp: 2026-12-21T16:28:51.176231+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the macOS Freefall application and its build copy to verify signing metadata. Both bundles report the same application identifier and no team identifier, which is relevant when checking deployment or ad-hoc signing behavior.

## Facts
- The installed app's macOS executable is /Applications/Freefall.app/Contents/MacOS/Freefall, reported as 10363104 bytes.
- codesign -dv shows Identifier=ai.freefall.app and TeamIdentifier=not set for /Applications/Freefall.app.
- The build copy /Users/davec/Work/freefall/app/build/Freefall.app has the same Identifier=ai.freefall.app and TeamIdentifier=not set.
- The filtered codesign output did not include CDHash or Authority lines.
- The command exited with code 0 and no error.

## Concepts
- macOS code signing
- codesign -dv
- application bundle identifier
- TeamIdentifier

## Files
- `/Applications/Freefall.app/Contents/MacOS/Freefall`
- `/Applications/Freefall.app`
- `/Users/davec/Work/freefall/app/build/Freefall.app`

_Importance: 3 · Confidence: 1_
