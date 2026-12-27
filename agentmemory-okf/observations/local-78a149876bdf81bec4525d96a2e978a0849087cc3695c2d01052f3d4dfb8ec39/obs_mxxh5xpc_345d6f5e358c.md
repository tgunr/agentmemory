---
type: CommandRun
title: Inspected Freefall app bundle and install script build logic
description: Terminal command in /Users/davec/Work/freefall checked /Applications/Freefall.app and scripts/install.sh
resource: agentmemory://observation/obs_mxxh5xpc_345d6f5e358c
tags: ["macOS .app bundle", "shell script installation", "build flag conditional logic", "commandrun"]
timestamp: 2026-12-21T16:14:01.440900+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

Ran a terminal command in the Freefall repository to verify the installed app bundle and inspect install.sh build flags. The command succeeded and showed the app bundle exists, with install.sh defaulting to app build and a --brain mode that disables it.

## Facts
- /Applications/Freefall.app exists and contains a Contents directory.
- scripts/install.sh sets APP_BUILD=1 by default at line 24.
- The --brain flag sets APP_BUILD=0 at line 29.
- install.sh gates app build and opening behavior using APP_BUILD and OPEN variables at lines 93, 105, and 110.
- The terminal command completed successfully with exit code 0.

## Concepts
- macOS .app bundle
- shell script installation
- build flag conditional logic

## Files
- `/Applications/Freefall.app/`
- `/Users/davec/Work/freefall/scripts/install.sh`

_Importance: 3 · Confidence: 1_
