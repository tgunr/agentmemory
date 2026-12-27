---
type: CommandRun
title: Checked Freefall.app code signing and Gatekeeper status
description: Verified installed app signature, notarization, build copy, and running state
resource: agentmemory://observation/obs_mxxihiex_c523d38862cb
tags: ["code signing", "notarization", "Gatekeeper", "spctl", "macOS app distribution", "Developer ID", "コードサイン", "公証", "commandrun"]
timestamp: 2026-12-21T16:51:01.113728+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Ran a terminal inspection of Freefall.app to verify its code signing chain, Gatekeeper acceptance via spctl, size, and whether a build copy exists on disk. The app is validly signed by David Carlton under Developer ID Team BG856GB4D8 but is rejected by spctl because it is not notarized. A separate build copy resides in the developer's workspace, and the app is not currently running.

## Facts
- /Applications/Freefall.app is signed with Developer ID Application: David Carlton (BG856GB4D8), timestamped Dec 21, 2026
- spctl rejected /Applications/Freefall.app: source=Unnotarized Developer ID
- Installed app size is 11M
- A build copy exists at /Users/davec/Work/freefall/app/build/Freefall.app
- Freefall.app is not currently running
- Command completed successfully (exit code 0)

## Concepts
- code signing
- notarization
- Gatekeeper
- spctl
- macOS app distribution
- Developer ID
- コードサイン
- 公証

## Files
- `/Applications/Freefall.app`
- `/Users/davec/Work/freefall/app/build/Freefall.app`

_Importance: 5 · Confidence: 1_
