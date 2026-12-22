---
type: CommandRun
title: Registered Freefall.app with macOS LaunchServices
description: Used lsregister to manage LaunchServices entries for Freefall.app
resource: agentmemory://observation/obs_mxxiaazw_6fcbdc9d0237
tags: ["LaunchServices", "lsregister", "macOS app registration", "commandrun"]
timestamp: 2026-12-21T16:45:24.908336+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Ran macOS LaunchServices lsregister to register the installed Freefall.app and remove outdated build-copy registrations. Verified the LaunchServices database contains multiple path entries for Freefall.app, including temporary update directories. This ensures the system correctly maps ai.freefall.app to the installed application bundle.

## Facts
- Registered /Applications/Freefall.app using lsregister -f
- Unregistered stale build copy at /Users/davec/Work/freefall/app/build/Freefall.app using lsregister -u
- LaunchServices database lists 5 paths for Freefall.app: /Applications/Freefall.app plus 4 temp update directories under /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/ff-update-*/Applications/Freefall.app
- Command completed successfully with exit code 0 in 8970ms

## Concepts
- LaunchServices
- lsregister
- macOS app registration

## Files
- `/Applications/Freefall.app`
- `/Users/davec/Work/freefall/app/build/Freefall.app`

_Importance: 5 · Confidence: 1_
